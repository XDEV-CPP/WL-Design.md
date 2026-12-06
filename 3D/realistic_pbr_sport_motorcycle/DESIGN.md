---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M045"
  slug: "sport_motorcycle"
  name_zh: "运动摩托车"
  name_en: "Sport Motorcycle"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "GAME_DRIVABLE_MOTORCYCLE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "CYLINDER"
      role: "FAIRING"
      detail: "LOD0"
    - type: "TORUS"
      role: "WHEEL"
      detail: "LOD0"
    - type: "BOX"
      role: "ENGINE_BLOCK"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "EXHAUST"
      detail: "LOD0"
    - type: "PLANE"
      role: "WINDSCREEN"
      detail: "LOD0"
  triangle_budget: 16000
  vertex_budget: 10400
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "CLEARCOAT_RED"
      workflow: "PBR_CLEARCOAT"
      base_color: "#C42B2B"
      metallic: 0.3
      roughness: 0.18
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "CARBON_FIBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0.3
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "BRUSHED_ALLOY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0B4B8"
      metallic: 0.9
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.78
    y: 1.15
    z: 2.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.37:0.55:1.00"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "VEHICLE_4_NODE"
  clip_count: 3
  clips:
    - name: "WHEEL_ROLL"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "LEAN_LEFT"
      frame_start: 61
      frame_end: 90
      fps: 30
      loop: false
    - name: "WHEELIE_ONCE"
      frame_start: 91
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "WHEEL_ROLL_TO_LEAN_LEFT_BLEND_0P2S"
  interaction_events:
    - event: "ON_THROTTLE"
      trigger: "KEY_W"
      response: "PLAY_WHEEL_ROLL"
    - event: "ON_LEAN"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_LEAN_LEFT"
    - event: "ON_STUNT"
      trigger: "KEY_SPACE"
      response: "PLAY_WHEELIE_ONCE"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 20000
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 8
  naming_rule: "M045_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_sport_motorcycle/DESIGN.md"
  design_dir: "realistic_pbr_sport_motorcycle"
  model_asset: "assets/M045_sport_motorcycle.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M045 运动摩托车（Sport Motorcycle），类别 VEHICLE，用途 GAME_DRIVABLE_MOTORCYCLE，风格 REALISTIC_PBR
- 几何：QUAD_DOMINANT_MANIFOLD，16000 三角面，10400 顶点，4 级 LOD
- 材质：4 槽，主色 #C42B2B，贴图 2048×2048
- 尺寸：0.78 × 1.15 × 2.1 m
- 动画：3 段（WHEEL_ROLL 0-60 帧 @30fps；LEAN_LEFT 61-90 帧 @30fps；WHEELIE_ONCE 91-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `sport_motorcycle`
- 限制：≤20000 三角面，≤2048 贴图，≤4 材质槽
