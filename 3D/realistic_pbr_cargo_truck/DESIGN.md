---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M043"
  slug: "cargo_truck"
  name_zh: "货运卡车"
  name_en: "Cargo Truck"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "LOGISTICS_SIMULATION_TRUCK"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P0"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CAB"
      detail: "LOD0"
    - type: "BOX"
      role: "TRAILER"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "WHEEL"
      detail: "LOD0"
    - type: "BOX"
      role: "CHASSIS"
      detail: "LOD0"
    - type: "PLANE"
      role: "MUD_FLAP"
      detail: "LOD0"
  triangle_budget: 26000
  vertex_budget: 16900
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "FLEET_BLUE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2C4A7A"
      metallic: 0.25
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "CORRUGATED_ALLOY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.8
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "REFLECTIVE_TAPE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E8D24A"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 2.5
    y: 3.4
    z: 8.6
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.29:0.40:1.00"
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
    - name: "TAILGATE_LIFT"
      frame_start: 61
      frame_end: 100
      fps: 30
      loop: false
    - name: "UNLOAD_CYCLE"
      frame_start: 101
      frame_end: 150
      fps: 30
      loop: false
  state_machine: "WHEEL_ROLL_TO_TAILGATE_LIFT_BLEND_0P2S"
  interaction_events:
    - event: "ON_DRIVE"
      trigger: "KEY_W"
      response: "PLAY_WHEEL_ROLL"
    - event: "ON_DOCK"
      trigger: "KEY_E"
      response: "PLAY_TAILGATE_LIFT"
    - event: "ON_UNLOAD"
      trigger: "TRIGGER_VOLUME"
      response: "PLAY_UNLOAD_CYCLE"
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
  max_triangles: 32500
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 16
  naming_rule: "M043_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_cargo_truck/DESIGN.md"
  design_dir: "realistic_pbr_cargo_truck"
  model_asset: "assets/M043_cargo_truck.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M043 货运卡车（Cargo Truck），类别 VEHICLE，用途 LOGISTICS_SIMULATION_TRUCK，风格 REALISTIC_PBR
- 几何：MANIFOLD_HARD_SURFACE，26000 三角面，16900 顶点，4 级 LOD
- 材质：4 槽，主色 #2C4A7A，贴图 2048×2048
- 尺寸：2.5 × 3.4 × 8.6 m
- 动画：3 段（WHEEL_ROLL 0-60 帧 @30fps；TAILGATE_LIFT 61-100 帧 @30fps；UNLOAD_CYCLE 101-150 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `cargo_truck`
- 限制：≤32500 三角面，≤2048 贴图，≤4 材质槽
