---
title: "自作ゲームエンジンにSkeletal Animationを組み込む [KaniVolcanoEngine]"
emoji: "🦴"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [Rust, Vulkan, glTF, gamedev, animation]
published: false
---


# はじめに
@[youtube](QOXb5ZmbUx4)

RustとVulkanで開発している自作ゲームエンジン[KaniVolcanoEngine](https://github.com/otinpan/KaniVolcano)のv0.8.1で、glTF/GLBモデルのSkeletal Animationに対応しました。

glTFとアニメーションについてはこちらをご覧ください。[glTF/GLBの内部構造とSkeletal Animationの仕組み](https://zenn.dev/otinpan/articles/069d728ded395d)

アニメーションの状態やJointの変換行列をECSで管理し、CPUで計算したSkinning行列をVulkanのStorage Buffer (SSBO) に格納して、Vertex Shaderで頂点を変形する方式です。

本記事では、glTFのSkeletal Animationの仕組みから、ECSへの組み込み、Vulkanを使用したGPU Skinningまでの実装について紹介します。

# 実装

## Skeletal glTF model

glTFでは、`nodes`、`skins`、`animations`などの情報を使用してSkeletal Animationを表現します。

例えば、以下のような構造です。

```json
{
  "nodes": [
    {
      "name": "ArmModel",
      "skin": 0,
      "mesh": 0
    },
    {
      "name": "RootBone",
      "children": [2]
    },
    {
      "name": "ElbowBone",
      "translation": [0.0, 1.0, 0.0],
      "rotation": [0.0, 0.0, 0.0, 1.0]
    }
  ],
  "skins": [
    {
      "inverseBindMatrices": 4,
      "joints": [1, 2]
    }
  ],
  "meshes": [
    {
      "primitives": [
        {
          "attributes": {
            "POSITION": 0,
            "JOINTS_0": 1,
            "WEIGHTS_0": 2
          }
        }
      ]
    }
  ],
  "animations": [
    {
      "channels": [
        {
          "sampler": 0,
          "target": {
            "node": 2,
            "path": "rotation"
          }
        }
      ],
      "samplers": [
        {
          "input": 5,
          "interpolation": "LINEAR",
          "output": 6
        }
      ]
    }
  ]
}
```


`ArmModel`はnodeであり、`skin`と`mesh`のフィールドを持ちます。
`skin`では、`joints`によってSkinningに使用するnodeの一覧を指定します。この例では、`RootBone`と`ElbowBone`がJointとして使用されます。
一方、`mesh`の各頂点には`JOINTS_0`と`WEIGHTS_0`という属性が存在します。これらには、各頂点がどのJointから、どの程度の影響を受けるかという情報が記録されています。
また、`animations`では、どのnodeのどの属性を変更するかを指定します。今回の例では、`ElbowBone`のRotationをキーフレームに基づいて変更します。

Skinningの具体的な計算は、以下のようになります。

1. 各nodeに対して、Translation、Rotation、Scaleからローカル変換行列を作成します。

   `Ml = TRS(Translation, Rotation, Scale)`

2. 親nodeの変換行列とローカル変換行列から、グローバル変換行列を作成します。

   `Mg = Mp × Ml`

   `Mp`は親nodeのグローバル変換行列です。

3. Skinning対象のmeshと、各Jointのグローバル変換行列を取得します。

4. `skins`で指定された各Jointについて、Skinning行列を計算します。

   `S[i] = inverse(Mg) × G_joints[i] × IBM[i]`

   - `S[i]`：Joint iのSkinning行列
   - `Mg`：Skinning対象のmesh nodeのグローバル変換行列
   - `G_joints[i]`：Joint iのグローバル変換行列
   - `IBM[i]`：Joint iのInverse Bind Matrix

5. Meshの各頂点が保持する`JOINTS_0`と`WEIGHTS_0`を使用して、頂点位置を計算します。

   `p' = Σ (weights[i] × S[joints[i]] × p)`

   `p`は変形前の頂点位置です。複数のJointによる変換結果をWeightで重み付けして合成します。

この計算はLinear Blend Skinningと呼ばれます。なお、上記の行列式は、meshのローカル空間でSkinningを行い、その後meshのグローバル変換を適用する方式を前提としています。

## KaniVolcanoEngineでの実装

KaniVolcanoEngineはECS (Entity Component System) を採用しています。Entity (オブジェクトのID) にデータであるComponentを付与し、System (ロジック) でそれらのデータを処理します。

glTFモデルをSpawnする際には、nodeの階層構造をECSのEntityとして展開します。

```text
モデルのroot Entity
├─ GltfModelRootComponent
├─ TransformComponent
├─ AnimationPlayerComponent
│
└─ node Entity
   ├─ ParentComponent → 親Entity
   ├─ NodeTransformComponent
   ├─ GlobalTransformComponent
   ├─ SkinningComponent (Nodeにskinがある場合)
   │  ├─ model_id / skin_index
   │  ├─ joints: [jointのEntityId, ...]
   │  └─ matrices: [JointごとのSkinning行列, ...]
   │
   ├─ primitive Entity
   │  ├─ ParentComponent
   │  ├─ TransformComponent
   │  ├─ GlobalTransformComponent
   │  ├─ MeshRendererComponent
   │  └─ VisibilityComponent
   │
   └─ child node Entity
      ├─ ParentComponent
      ├─ NodeTransformComponent
      ├─ GlobalTransformComponent
      └─ …
```

各Componentの役割は以下のとおりです。

| Component | 役割 |
|---|---|
| GltfModelRootComponent | モデル資産のIDと、glTFのnode番号からEntityへの対応表を保持します。 |
| TransformComponent | モデル全体やprimitiveのローカル変換を保持します。 |
| AnimationPlayerComponent | 再生対象・時刻・速度・ループ状態を保持します。 |
| ParentComponent | 親Entityを指定し、階層を表現します。 |
| NodeTransformComponent | glTF nodeのTranslation・Quaternion Rotation・Scaleを保持します。 |
| GlobalTransformComponent | 親子変換を合成したワールド行列を保持します。 |
| SkinningComponent | 使用するSkin、JointのEntity一覧、計算結果の行列配列を保持します。 |
| MeshRendererComponent | GPUメッシュとMaterialを保持し、描画対象を指定します。 |
| VisibilityComponent | 表示・非表示を指定します。 |

アニメーション再生時には、以下の順番で処理します。

1. AnimationSystemでNodeTransformを更新します。各nodeのTranslation、Rotation、Scaleをキーフレームに基づいて補間します。
2. TransformSystemでGlobalTransformComponentを更新します。親子階層に基づいてグローバル変換行列を計算します。
3. SkinningSystemでSkinningComponentを更新します。各Jointのグローバル変換行列からSkinning行列を計算します。
4. Vertex Shaderで各頂点の座標を計算します。GPUに`joints`、`weights`などの頂点データを渡し、Skinning行列を使用して頂点を変形します。

Skinning行列はCPU側で計算するため、その結果をGPUへ渡す必要があります。

そこで、`SkinningComponent`からSkinning行列の参照をRendererへ渡します。

```rust
pub unsafe fn render(&mut self, window: &Window) -> Result<()> {
    let skins = self.scheduler.render_system.skinning_entities
        .iter()
        .map(|&entity| {
            self.world
                .get_component::<SkinningComponent>(entity)
                .map(|skin| skin.matrices.as_slice())
                .with_context(|| {
                    format!("SkinningComponent missing for {entity:?}")
                })
        })
        .collect::<Result<Vec<_>>>()?;

    self.renderer.render(window, &skins)
}
```

Renderer側では、毎回すべてのSkinning行列をBuffer (保存領域) の先頭から書き直します。現在のBuffer容量が不足した場合のみ、より大きなBufferを再確保します。

キャラクターのJoint行列はアニメーションによってほぼ毎フレーム変化するため、差分更新は行わず、すべて上書きする方式を採用しています。

Skinning行列の保存にはVulkanのStorage Buffer (SSBO) を使用します。

Bufferの作成時には、以下のフラグを指定します。

- `STORAGE_BUFFER`：ShaderからStorage Bufferとして参照できるようにします。多数のSkinning行列を配列として扱う用途に適しています。
- `HOST_VISIBLE`：CPUからBufferのメモリにアクセス可能にします。
- `HOST_COHERENT`：CPUから書き込んだデータをGPUから参照する際、明示的なFlushが不要になります。ただし、CPUとGPUの実行同期は別途必要です。

`upload_skinning_matrices()`では、CPU上で計算したSkinning行列をStorage Buffer (SSBO) にコピーします。

`buffer::create_buffer()`でBufferとメモリ領域を確保し、`map_memory()`でCPUからアクセスするためのポインタを取得します。`copy_nonoverlapping()`では、CPU上のMatrix4配列を、マッピングされたメモリ領域へコピーします。

また、Bufferを再確保した場合には、`update_descriptor_sets()`でDescriptor Setを更新し、Shaderが新しいBufferを参照できるようにします。その後、古いBufferを解放します。

これにより、Bufferの容量が十分な場合は再確保やDescriptor Setの更新を行わず、Skinning行列の書き込みだけで更新できます。

以下は`upload_skinning_matrices()`の主要な処理を抜粋したものです。

```rust
unsafe fn upload_skinning_matrices(&mut self, skins: &[&[Matrix4<f32>]]) -> Result<()> {
    ...
    // 現在のフレームに対応するBuffer
    let frame = &mut self.skinning_buffers[self.frame];

    // 容量が不足した場合のみ再確保
    let grow = count > frame.capacity;

    let (buffer, memory) = if grow {
        buffer::create_buffer(
            &self.instance,
            &self.device,
            &self.data,
            (capacity * matrix_size) as vk::DeviceSize,
            vk::BufferUsageFlags::STORAGE_BUFFER,
            vk::MemoryPropertyFlags::HOST_VISIBLE
                | vk::MemoryPropertyFlags::HOST_COHERENT,
        )?
    } else {
        (frame.buffer, frame.memory)
    };

    // CPUからアクセス可能なポインタを取得
    let mapped = self.device.map_memory(
        memory,
        0,
        bytes as u64,
        vk::MemoryMapFlags::empty(),
    )?;

    // 全Skinning行列を先頭からコピー
    let mut offset = 0usize;

    for skin in skins {
        std::ptr::copy_nonoverlapping(
            skin.as_ptr().cast::<u8>(),
            mapped.cast::<u8>().add(offset * matrix_size),
            skin.len() * matrix_size,
        );

        frame.ranges.push(SkinningRange {
            offset: offset as u32,
            count: skin.len() as u32,
        });

        offset += skin.len();
    }
    ...

    self.device.unmap_memory(memory);
    ...

    Ok(())
}
```

Bufferを再確保した場合は、Descriptor Setも更新します。

```rust
if grow {
    let buffer_infos = [vk::DescriptorBufferInfo::builder()
        .buffer(buffer)
        .offset(0)
        .range((capacity * matrix_size) as vk::DeviceSize)];

    let write = vk::WriteDescriptorSet::builder()
        .dst_set(self.data.skinning_descriptor_sets[self.frame])
        .dst_binding(0)
        .descriptor_type(vk::DescriptorType::STORAGE_BUFFER)
        .buffer_info(&buffer_infos);

    self.device.update_descriptor_sets(
        &[write],
        &[] as &[vk::CopyDescriptorSet],
    );

    // 古いBufferを解放して新しいBufferへ切り替える
    self.device.destroy_buffer(frame.buffer, None);
    self.device.free_memory(frame.memory, None);

    frame.buffer = buffer;
    frame.memory = memory;
    frame.capacity = capacity;
}
```

実際のBufferはフレームごとに管理しており、GPUが使用中のBufferを書き換えないようにしています。

### Graphics PipelineとShader

PipelineとShaderでは、以下のように設定することで、Vertex ShaderからDescriptor Setを通して、Skinning行列が格納されたBufferを参照します。

`skinned_pbr3d_pipeline`

```rust
let set_layouts = &[
    data.pbr_global_descriptor_set_layout,   // set = 0
    data.pbr_material_descriptor_set_layout, // set = 1
    data.light_descriptor_set_layout,        // set = 2
    data.skinning_descriptor_set_layout,     // set = 3
];
```

`skinned_pbr3d.vert`

```glsl
layout(std430, set = 3, binding = 0) readonly buffer SkinningBuffer {
    mat4 jointMatrices[];
} skinning;
```

ここでは、Pipeline Layoutの`set = 3`にSkinning用Descriptor Set Layoutを登録しています。

また、Vertex Shader側で`set = 3, binding = 0`を指定することで、Skinning行列を格納したSSBOを参照できるようにします。

描画時には、`cmd_bind_descriptor_sets()`でSkinning用Descriptor Setをバインドします。また、各モデルインスタンスが使用するSkinning行列の開始位置と個数を、`cmd_push_constants()`を用いてShaderへ渡します。

Vertex Shaderでは、Push Constantsから取得した開始位置と、各頂点が保持するJoint IndexおよびWeightに基づいて、対応するSkinning行列を読み取り、頂点位置を変形します。

```rust
// Skinning用SSBOをset = 3にバインド
renderer.device.cmd_bind_descriptor_sets(
    command_buffer,
    vk::PipelineBindPoint::GRAPHICS,
    pipeline.layout,
    3,
    &[renderer.data.skinning_descriptor_sets[renderer.frame]],
    &[],
);

// 描画対象のSkinning行列の範囲を取得
let range = object.skin_index
    .and_then(|index| {
        renderer.skinning_buffers
            .get(renderer.frame)?
            .ranges.get(index)
    })
    .ok_or_else(|| anyhow!("Missing skinning range"))?;

// 開始位置と行列数をPush Constantsに設定
pbr_material.normal_params[2] = f32::from_bits(range.offset);
pbr_material.normal_params[3] = f32::from_bits(range.count);

let pbr_material_bytes = std::slice::from_raw_parts(
    &pbr_material as *const PbrMaterialPushConstants as *const u8,
    size_of::<PbrMaterialPushConstants>(),
);

// Push ConstantsをShaderへ渡す
renderer.device.cmd_push_constants(
    command_buffer,
    pipeline.layout,
    vk::ShaderStageFlags::VERTEX | vk::ShaderStageFlags::FRAGMENT,
    64,
    pbr_material_bytes,
);
```

`range.offset`はSSBO内におけるSkinning行列の開始インデックス、`range.count`は使用する行列数です。

なお、`f32::from_bits()`は整数値を浮動小数点数へ変換するのではなく、`u32`のビット列をそのまま保持するために使用しています。

Vertex Shader側では、この開始位置に各頂点のJoint Indexを加算することで、対応するSkinning行列を取得します。

例えば、頂点が4つのJointから影響を受ける場合は、概念的に以下のように計算します。

```glsl
mat4 skinMatrix = mat4(0.0);

for (int i = 0; i < 4; i++) {
    uint jointIndex = inJoints[i];
    float weight = inWeights[i];

    skinMatrix +=
        skinning.jointMatrices[skinOffset + jointIndex] * weight;
}

vec4 skinnedPosition =
    skinMatrix * vec4(inPosition, 1.0);
```


このように、複数のモデルインスタンスのSkinning行列を共通のSSBOで管理し、描画時にPush Constantsで参照する範囲を指定することで、それぞれのモデルに対応する頂点変形を行っています。

# 使用方法
以下のようにモデルをロードします。
```rust
app.load_gltf_model(
    "animation_model",
    "assets/models/box_animated.glb",
    true,
)?;

app.load_gltf_model(
    "skeletal_model",
    "assets/models/cesium_man.glb",
    true,
)?;

app.load_gltf_model(
    "fox",
    "assets/models/fox.glb",
    true,
)?;
app.load_gltf_model(
    "robot",
    "assets/models/robot.glb",
    true
)?;
```

`AnimationScene`を作成して、ロードしたモデルからオブジェクトを作成します。
`spawn_gltf_model()`では、nodeごとにEntityを作成し、`NodeTransformComponent`などを付与します。rootのEntityには`GltfModelRootComponent`を付与します。`SkeletalAnimationSystem`でこれらのComponentを用いて計算することで、描画結果にアニメーションが反映されます。

プレイヤーは`KeyCode:Digit1`、`KeyCode::Digit2`、`KeyCode::Digit3`を押し込むことで、それぞれのモデルのアニメーションを再生することが出来ます。この例では、`animations`で定義された一番上のアニメーションを再生します。
```rust
use kani_volcano_engine::prelude::*;
use anyhow::Result;
use cgmath::vec3;
use winit::keyboard::KeyCode;
use crate::{ChangeSceneCommand};

pub struct AnimationScene{
    scene_id: SceneId,
}

impl Scene for AnimationScene{
    fn name(&self) -> String{
        "AnimationScene".to_string()
    }

    fn on_enter(&mut self, context: &mut SceneContext<'_>) -> Result<()>{
        self.scene_id=context.scene_id();
        self.create_camera(context)?;
        self.add_update_systems(context);
        self.create_models(context)?;
        Ok(())
    }

    fn update(&mut self, _context: &mut UpdateContext<'_>) -> Result<()>{
        Ok(())
    }

    fn on_exit(&mut self, _context: &mut SceneContext<'_>) -> Result<()>{
        Ok(())
    }
}

impl AnimationScene{
    fn create_camera(&mut self, context: &mut SceneContext<'_>) -> Result<()> {
        // 省略
        Ok(())
    }
    fn create_models(&mut self, context: &mut SceneContext<'_>) -> Result<()>{
        // skin情報を持たないgltfモデルの生成
        let node_model=context.spawn_gltf_model(
            "animation_model", // モデルの指定
            Transform{
                position: vec3(0.0,-2.0,0.0),
                ..Default::default()
            },
            None, // Materialの上書き
        )?;

        // skin情報を持つgltfモデルの生成
        let skeletal_model0=context.spawn_gltf_model(
            "skeletal_model",
            Transform{
                position: vec3(0.0,1.0,0.0),
                rotation: vec3(90.0,90.0,0.0),
                ..Default::default()
            },
            None
        )?;
        let skeletal_model1=context.spawn_gltf_model(
            "fox",
            Transform{
                position: vec3(0.0,3.0,0.0),
                rotation: vec3(90.0,90.0,0.0),
                scale: vec3(0.2,0.2,0.2),
            },
            None
        )?;

        let skeletal_model2=context.spawn_gltf_model(
            "robot",
            Transform { 
                position: vec3(0.0, 5.0,0.0), 
                rotation: vec3(90.0,90.0,0.0),
                scale: vec3(1.0, 1.0,1.0)
            },
            None
        )?;

        anyhow::ensure!(count > 0, "Model 'fox' has no animations");
        self.bind_commands(context, node_model, skeletal_model0, skeletal_model1, skeletal_model2);
        println!("Space: node animation; Left: skeletal model (y=1); Right: skeletal model (y=2)");

        Ok(())
    }

    fn add_update_systems(&mut self, context: &mut SceneContext<'_>){
        context.add_update_system("camera", CameraSystem);
        context.add_fixed_update_system("animation", AnimationSystem::default());
    }

    fn bind_commands(
        &mut self,
        context: &mut SceneContext<'_>, 
        node_anim: EntityId,
        skeletal0: EntityId,
        skeletal1: EntityId,
        skeletal2: EntityId,
    ){
        context.bind_input_command(
            KeyCode::Digit0,
            InputTrigger::Pressed,
            ChangeSceneCommand{
                next_scene: "Basic3dScene".to_string(),
            },
        );

        context.bind_input_command(
            KeyCode::Space,
            InputTrigger::Pressed,
            StartAnimation { entity: node_anim },
        );

        context.bind_input_command(
            KeyCode::Digit1,
            InputTrigger::Pressed,
            StartSkeletalAnimation{ entity: skeletal0}
        );
        context.bind_input_command(
            KeyCode::Digit2,
            InputTrigger::Pressed,
            StartSkeletalAnimation{ entity: skeletal1}
        );
        context.bind_input_command(
            KeyCode::Digit3,
            InputTrigger::Pressed,
            StartSkeletalAnimation{ entity: skeletal2}
        )
    }
}

impl Default for AnimationScene{
    fn default() -> Self{
        Self { scene_id: SceneId(0)}
    }
}
struct StartAnimation{
    entity: EntityId
}

impl Command for StartAnimation{
    fn id(&self) -> String{
        format!("start animation {:?}", self.entity)
    }

    fn execute(&self, context: &mut CommandContext<'_>) -> Result<()>{
        context.play_animation(self.entity, 0)
    }
}


struct StartSkeletalAnimation{
    entity: EntityId
}

impl Command for StartSkeletalAnimation{
    fn id(&self) -> String{
        format!("start skeletal animation {:?}", self.entity)
    }

    fn execute(&self, context: &mut CommandContext<'_>) -> Result<()>{
        context.play_animation(self.entity, 0)
    }
}
```

# まとめ
自作ゲームエンジンKaniVolcanoEngineに実装したSkeletal Animationについて紹介しました。

今回の実装では、アニメーションの再生やNodeの変換をECSで管理し、CPUで計算したSkinning行列をVulkanのStorage Buffer (SSBO) に格納して、Vertex Shaderで頂点を変形する方式を採用しました。

また、複数のSkinning行列を共通のSSBOで管理し、PushConstantsによって描画対象の行列を指定することで、それぞれのモデルが独立してアニメーションを再生できるようになりました。

# 参考資料

* [ゲームエンジンアーキテクチャ第3版](https://www.borndigital.co.jp/book/19115/)
* [Vulkan Tutorial (Rust)](https://kylemayes.github.io/vulkanalia/)
* [Khronos Vulkan Tutorial](https://docs.vulkan.org/tutorial/latest/00_Introduction.html)
* [glTF 2.0 Specification](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
* [glTF/GLBの内部構造とSkeletal Animationの仕組み](https://zenn.dev/otinpan/articles/069d728ded395d)

