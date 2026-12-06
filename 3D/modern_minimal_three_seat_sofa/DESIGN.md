---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M023"
  slug: "three_seat_sofa"
  name_zh: "三人沙发"
  name_en: "Three Seat Sofa"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "LOUNGE_SEATING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "BOX"
      role: "FRAME"
      detail: "LOD0"
    - type: "BOX"
      role: "CUSHION"
      detail: "LOD0"
    - type: "CAPSULE"
      role: "ARMREST"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LEG"
      detail: "LOD0"
  triangle_budget: 6200
  vertex_budget: 4030
  lod_levels: 3
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "LINEN_GREY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9A9C9C"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "LEATHER_PIPING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A3D40"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "WALNUT_LEG"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A3D26"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 2.2
    y: 0.85
    z: 0.95
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.39:0.43"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "CUSHION_SETTLE"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
  state_machine: "CUSHION_SETTLE_SINGLE_STATE"
  interaction_events:
    - event: "ON_SIT"
      trigger: "COLLISION_ENTER"
      response: "PLAY_CUSHION_SETTLE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 7750
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M023_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_three_seat_sofa/DESIGN.md"
  design_dir: "modern_minimal_three_seat_sofa"
  model_asset: "assets/M023_three_seat_sofa.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M023 三人沙发（Three Seat Sofa），类别 FURNITURE，用途 LOUNGE_SEATING，风格 MODERN_MINIMAL
- 几何：QUAD_DOMINANT_MANIFOLD，6200 三角面，4030 顶点，3 级 LOD
- 材质：3 槽，主色 #9A9C9C，贴图 1024×1024
- 尺寸：2.2 × 0.85 × 0.95 m
- 动画：1 段（CUSHION_SETTLE 0-30 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `three_seat_sofa`
- 限制：≤7750 三角面，≤1024 贴图，≤3 材质槽
