---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M047"
  slug: "small_aircraft"
  name_zh: "小型飞机"
  name_en: "Small Aircraft"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "FLIGHT_SIM_AIRCRAFT"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P0"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "SPINDLE"
      role: "FUSELAGE"
      detail: "LOD0"
    - type: "PLANE"
      role: "WING"
      detail: "LOD0"
    - type: "PLANE"
      role: "TAILPLANE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "PROPELLER"
      detail: "LOD0"
    - type: "BOX"
      role: "LANDING_GEAR"
      detail: "LOD0"
  triangle_budget: 24000
  vertex_budget: 15600
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "WHITE_LIVERY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E8E8E4"
      metallic: 0.2
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "ALUMINUM_SKIN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0B4B8"
      metallic: 0.85
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "GLASS_CANOPY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A3A44"
      metallic: 0.1
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 11
    y: 3.2
    z: 8.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.29:0.75"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "AIRCRAFT_6_NODE"
  clip_count: 3
  clips:
    - name: "PROP_SPIN"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "AILERON_ROLL"
      frame_start: 61
      frame_end: 90
      fps: 30
      loop: false
    - name: "FLAP_DEPLOY"
      frame_start: 91
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "PROP_SPIN_TO_AILERON_ROLL_BLEND_0P2S"
  interaction_events:
    - event: "ON_TAKEOFF"
      trigger: "KEY_W"
      response: "PLAY_PROP_SPIN"
    - event: "ON_ROLL"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_AILERON_ROLL"
    - event: "ON_LANDING"
      trigger: "ALTITUDE_LT_10M"
      response: "PLAY_FLAP_DEPLOY"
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
  max_triangles: 30000
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 12
  naming_rule: "M047_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_small_aircraft/DESIGN.md"
  design_dir: "realistic_pbr_small_aircraft"
  model_asset: "assets/M047_small_aircraft.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M047 小型飞机（Small Aircraft），类别 VEHICLE，用途 FLIGHT_SIM_AIRCRAFT，风格 REALISTIC_PBR
- 几何：QUAD_DOMINANT_MANIFOLD，24000 三角面，15600 顶点，4 级 LOD
- 材质：4 槽，主色 #E8E8E4，贴图 2048×2048
- 尺寸：11 × 3.2 × 8.2 m
- 动画：3 段（PROP_SPIN 0-60 帧 @30fps；AILERON_ROLL 61-90 帧 @30fps；FLAP_DEPLOY 91-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `small_aircraft`
- 限制：≤30000 三角面，≤2048 贴图，≤4 材质槽
