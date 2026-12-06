---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M041"
  slug: "sedan_car"
  name_zh: "四门轿车"
  name_en: "Sedan Car"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "GAME_DRIVABLE_SEDAN"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P0"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "BOX"
      role: "BODY_SHELL"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "WHEEL"
      detail: "LOD0"
    - type: "PLANE"
      role: "GLAZING"
      detail: "LOD0"
    - type: "BOX"
      role: "CHASSIS"
      detail: "LOD0"
    - type: "SPHERE"
      role: "HEADLAMP"
      detail: "LOD0"
  triangle_budget: 28000
  vertex_budget: 18200
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "CLEARCOAT_PAINT"
      workflow: "PBR_CLEARCOAT"
      base_color: "#B22222"
      metallic: 0.3
      roughness: 0.18
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "CHROME_TRIM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C2C6CA"
      metallic: 0.9
      roughness: 0.2
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "GLASS_TINT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A3A44"
      metallic: 0.1
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.85
    y: 1.45
    z: 4.6
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.40:0.32:1.00"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "VEHICLE_8_NODE"
  clip_count: 3
  clips:
    - name: "WHEEL_ROLL"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "STEER_LEFT"
      frame_start: 61
      frame_end: 90
      fps: 30
      loop: false
    - name: "DOOR_OPEN"
      frame_start: 91
      frame_end: 125
      fps: 30
      loop: false
  state_machine: "WHEEL_ROLL_TO_STEER_LEFT_BLEND_0P2S"
  interaction_events:
    - event: "ON_DRIVE"
      trigger: "KEY_W"
      response: "PLAY_WHEEL_ROLL"
    - event: "ON_STEER"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_STEER_LEFT"
    - event: "ON_ENTER"
      trigger: "KEY_F"
      response: "PLAY_DOOR_OPEN"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 35000
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 16
  naming_rule: "M041_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_sedan_car/DESIGN.md"
  design_dir: "realistic_pbr_sedan_car"
  model_asset: "assets/M041_sedan_car.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M041 四门轿车（Sedan Car），类别 VEHICLE，用途 GAME_DRIVABLE_SEDAN，风格 REALISTIC_PBR
- 几何：QUAD_DOMINANT_MANIFOLD，28000 三角面，18200 顶点，4 级 LOD
- 材质：4 槽，主色 #B22222，贴图 2048×2048
- 尺寸：1.85 × 1.45 × 4.6 m
- 动画：3 段（WHEEL_ROLL 0-60 帧 @30fps；STEER_LEFT 61-90 帧 @30fps；DOOR_OPEN 91-125 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `sedan_car`
- 限制：≤35000 三角面，≤2048 贴图，≤4 材质槽
