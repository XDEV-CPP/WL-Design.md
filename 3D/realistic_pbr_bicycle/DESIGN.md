---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M046"
  slug: "bicycle"
  name_zh: "自行车"
  name_en: "Bicycle"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "URBAN_MOBILITY_BICYCLE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TUBULAR_FRAME"
  primitives:
    - type: "TORUS"
      role: "WHEEL"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "FRAME_TUBE"
      detail: "LOD0"
    - type: "BOX"
      role: "CRANK"
      detail: "LOD0"
    - type: "PLANE"
      role: "CHAIN"
      detail: "LOD0"
    - type: "BOX"
      role: "SADDLE"
      detail: "LOD0"
  triangle_budget: 5200
  vertex_budget: 3380
  lod_levels: 3
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "POWDER_FRAME"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2F7DF4"
      metallic: 0.4
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "STEEL_CHAIN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A8E92"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "SADDLE_LEATHER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A2A1E"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.65
    y: 1.05
    z: 1.75
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.37:0.60:1.00"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "VEHICLE_4_NODE"
  clip_count: 3
  clips:
    - name: "PEDAL_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "STEER_LOOP"
      frame_start: 61
      frame_end: 90
      fps: 30
      loop: true
    - name: "BRAKE_ONCE"
      frame_start: 91
      frame_end: 110
      fps: 30
      loop: false
  state_machine: "PEDAL_LOOP_TO_STEER_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_PEDAL"
      trigger: "KEY_W"
      response: "PLAY_PEDAL_LOOP"
    - event: "ON_STEER"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_STEER_LOOP"
    - event: "ON_BRAKE"
      trigger: "KEY_S"
      response: "PLAY_BRAKE_ONCE"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 6500
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 8
  naming_rule: "M046_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_bicycle/DESIGN.md"
  design_dir: "realistic_pbr_bicycle"
  model_asset: "assets/M046_bicycle.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M046 自行车（Bicycle），类别 VEHICLE，用途 URBAN_MOBILITY_BICYCLE，风格 REALISTIC_PBR
- 几何：TUBULAR_FRAME，5200 三角面，3380 顶点，3 级 LOD
- 材质：4 槽，主色 #2F7DF4，贴图 2048×2048
- 尺寸：0.65 × 1.05 × 1.75 m
- 动画：3 段（PEDAL_LOOP 0-60 帧 @30fps；STEER_LOOP 61-90 帧 @30fps；BRAKE_ONCE 91-110 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `bicycle`
- 限制：≤6500 三角面，≤2048 贴图，≤4 材质槽
