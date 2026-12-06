---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M029"
  slug: "bar_stool"
  name_zh: "吧台凳"
  name_en: "Bar Stool"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "COUNTER_SEATING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "SEAT"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STEM"
      detail: "LOD0"
    - type: "TORUS"
      role: "FOOTREST"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "BASE"
      detail: "LOD0"
  triangle_budget: 1700
  vertex_budget: 1105
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "LEATHER_SEAT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A3E32"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "CHROME_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C2C6CA"
      metallic: 0.9
      roughness: 0.2
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "RUBBER_FOOT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#222426"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.38
    y: 0.75
    z: 0.38
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.51:1.00:0.51"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "SWIVEL_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "HEIGHT_ADJUST"
      frame_start: 61
      frame_end: 90
      fps: 30
      loop: false
  state_machine: "SWIVEL_LOOP_TO_HEIGHT_ADJUST_BLEND_0P2S"
  interaction_events:
    - event: "ON_SWIVEL"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_SWIVEL_LOOP"
    - event: "ON_ADJUST"
      trigger: "KEY_E"
      response: "PLAY_HEIGHT_ADJUST"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2125
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M029_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_bar_stool/DESIGN.md"
  design_dir: "modern_minimal_bar_stool"
  model_asset: "assets/M029_bar_stool.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M029 吧台凳（Bar Stool），类别 FURNITURE，用途 COUNTER_SEATING，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，1700 三角面，1105 顶点，2 级 LOD
- 材质：3 槽，主色 #7A3E32，贴图 1024×1024
- 尺寸：0.38 × 0.75 × 0.38 m
- 动画：2 段（SWIVEL_LOOP 0-60 帧 @30fps；HEIGHT_ADJUST 61-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `bar_stool`
- 限制：≤2125 三角面，≤1024 贴图，≤3 材质槽
