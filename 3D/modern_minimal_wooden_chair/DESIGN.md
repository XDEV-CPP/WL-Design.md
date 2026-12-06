---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M021"
  slug: "wooden_chair"
  name_zh: "四腿木椅"
  name_en: "Wooden Chair"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "SEATING_DINING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "PLANE"
      role: "SEAT"
      detail: "LOD0"
    - type: "BOX"
      role: "LEG"
      detail: "LOD0"
    - type: "PLANE"
      role: "BACKREST"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "RUNG"
      detail: "LOD0"
  triangle_budget: 2800
  vertex_budget: 1820
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "OAK_VENEER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B98A55"
      metallic: 0
      roughness: 0.65
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "MATTE_LACQUER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2E3136"
      metallic: 0.1
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.45
    y: 0.9
    z: 0.48
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.50:1.00:0.53"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "PULL_OUT_ONCE"
      frame_start: 0
      frame_end: 24
      fps: 30
      loop: false
  state_machine: "PULL_OUT_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_INTERACT"
      trigger: "POINTER_DOWN"
      response: "PLAY_PULL_OUT_ONCE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3500
  max_texture_size: 1024
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M021_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_wooden_chair/DESIGN.md"
  design_dir: "modern_minimal_wooden_chair"
  model_asset: "assets/M021_wooden_chair.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M021 四腿木椅（Wooden Chair），类别 FURNITURE，用途 SEATING_DINING，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，2800 三角面，1820 顶点，2 级 LOD
- 材质：2 槽，主色 #B98A55，贴图 1024×1024
- 尺寸：0.45 × 0.9 × 0.48 m
- 动画：1 段（PULL_OUT_ONCE 0-24 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `wooden_chair`
- 限制：≤3500 三角面，≤1024 贴图，≤2 材质槽
