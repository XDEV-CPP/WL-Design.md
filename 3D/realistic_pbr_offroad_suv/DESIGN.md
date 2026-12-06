---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M042"
  slug: "offroad_suv"
  name_zh: "越野车"
  name_en: "Offroad SUV"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "GAME_OFFROAD_VEHICLE"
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
      role: "ROOF_RACK"
      detail: "LOD0"
    - type: "BOX"
      role: "CHASSIS"
      detail: "LOD0"
    - type: "BOX"
      role: "BUMPER"
      detail: "LOD0"
  triangle_budget: 32000
  vertex_budget: 20800
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "MATTE_PAINT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3C5238"
      metallic: 0.2
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "STEEL_RACK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6A6E72"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "ALL_TERRAIN_TIRE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#222426"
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
    x: 2
    y: 1.9
    z: 4.85
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.41:0.39:1.00"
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
    - name: "SUSPENSION_FLEX"
      frame_start: 61
      frame_end: 100
      fps: 30
      loop: true
    - name: "DIFF_LOCK"
      frame_start: 101
      frame_end: 125
      fps: 30
      loop: false
  state_machine: "WHEEL_ROLL_TO_SUSPENSION_FLEX_BLEND_0P2S"
  interaction_events:
    - event: "ON_DRIVE"
      trigger: "KEY_W"
      response: "PLAY_WHEEL_ROLL"
    - event: "ON_TERRAIN"
      trigger: "SLOPE_GT_15DEG"
      response: "PLAY_SUSPENSION_FLEX"
    - event: "ON_LOCK"
      trigger: "KEY_L"
      response: "PLAY_DIFF_LOCK"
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
  max_triangles: 40000
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 16
  naming_rule: "M042_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_offroad_suv/DESIGN.md"
  design_dir: "realistic_pbr_offroad_suv"
  model_asset: "assets/M042_offroad_suv.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M042 越野车（Offroad SUV），类别 VEHICLE，用途 GAME_OFFROAD_VEHICLE，风格 REALISTIC_PBR
- 几何：QUAD_DOMINANT_MANIFOLD，32000 三角面，20800 顶点，4 级 LOD
- 材质：4 槽，主色 #3C5238，贴图 2048×2048
- 尺寸：2 × 1.9 × 4.85 m
- 动画：3 段（WHEEL_ROLL 0-60 帧 @30fps；SUSPENSION_FLEX 61-100 帧 @30fps；DIFF_LOCK 101-125 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `offroad_suv`
- 限制：≤40000 三角面，≤2048 贴图，≤4 材质槽
