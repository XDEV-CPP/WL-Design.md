---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M044"
  slug: "city_bus"
  name_zh: "城市公交车"
  name_en: "City Bus"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "URBAN_TRANSIT_BUS"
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
    - type: "PLANE"
      role: "GLAZING"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "WHEEL"
      detail: "LOD0"
    - type: "PLANE"
      role: "DOOR_PANEL"
      detail: "LOD0"
    - type: "BOX"
      role: "ROOF_HVAC"
      detail: "LOD0"
  triangle_budget: 30000
  vertex_budget: 19500
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "TRANSIT_RED"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A83232"
      metallic: 0.2
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "GLASS_TINT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A3A44"
      metallic: 0.1
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "ALUMINUM_TRIM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0B4B8"
      metallic: 0.85
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 2.55
    y: 3.1
    z: 11.5
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.22:0.27:1.00"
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
    - name: "DOOR_FOLD"
      frame_start: 61
      frame_end: 95
      fps: 30
      loop: false
    - name: "KNEEL_ONCE"
      frame_start: 96
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "WHEEL_ROLL_TO_DOOR_FOLD_BLEND_0P2S"
  interaction_events:
    - event: "ON_ROUTE"
      trigger: "KEY_W"
      response: "PLAY_WHEEL_ROLL"
    - event: "ON_STOP"
      trigger: "TRIGGER_VOLUME"
      response: "PLAY_DOOR_FOLD"
    - event: "ON_ACCESSIBLE"
      trigger: "KEY_K"
      response: "PLAY_KNEEL_ONCE"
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
  max_triangles: 37500
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 16
  naming_rule: "M044_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_city_bus/DESIGN.md"
  design_dir: "realistic_pbr_city_bus"
  model_asset: "assets/M044_city_bus.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M044 城市公交车（City Bus），类别 VEHICLE，用途 URBAN_TRANSIT_BUS，风格 REALISTIC_PBR
- 几何：QUAD_DOMINANT_MANIFOLD，30000 三角面，19500 顶点，4 级 LOD
- 材质：4 槽，主色 #A83232，贴图 2048×2048
- 尺寸：2.55 × 3.1 × 11.5 m
- 动画：3 段（WHEEL_ROLL 0-60 帧 @30fps；DOOR_FOLD 61-95 帧 @30fps；KNEEL_ONCE 96-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `city_bus`
- 限制：≤37500 三角面，≤2048 贴图，≤4 材质槽
