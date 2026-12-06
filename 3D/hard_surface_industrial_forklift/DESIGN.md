---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M069"
  slug: "forklift"
  name_zh: "叉车"
  name_en: "Forklift"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "WAREHOUSE_FORKLIFT"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CHASSIS"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "WHEEL"
      detail: "LOD0"
    - type: "BOX"
      role: "MAST"
      detail: "LOD0"
    - type: "PLANE"
      role: "FORK"
      detail: "LOD0"
    - type: "BOX"
      role: "COUNTERWEIGHT"
      detail: "LOD0"
  triangle_budget: 18000
  vertex_budget: 11700
  lod_levels: 4
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "SAFETY_YELLOW"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E0A017"
      metallic: 0.2
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "TIRE_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "HYDRAULIC_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A8E92"
      metallic: 0.9
      roughness: 0.32
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "CAB_GLASS"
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
    x: 1.3
    y: 2.2
    z: 2.8
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.46:0.79:1.00"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "VEHICLE_8_NODE"
  clip_count: 3
  clips:
    - name: "DRIVE_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "MAST_LIFT"
      frame_start: 61
      frame_end: 110
      fps: 30
      loop: false
    - name: "TILT_ONCE"
      frame_start: 111
      frame_end: 135
      fps: 30
      loop: false
  state_machine: "DRIVE_LOOP_TO_MAST_LIFT_BLEND_0P2S"
  interaction_events:
    - event: "ON_DRIVE"
      trigger: "KEY_W"
      response: "PLAY_DRIVE_LOOP"
    - event: "ON_LIFT"
      trigger: "KEY_E"
      response: "PLAY_MAST_LIFT"
    - event: "ON_TILT"
      trigger: "AXIS_VERTICAL"
      response: "PLAY_TILT_ONCE"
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
  max_triangles: 22500
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 16
  naming_rule: "M069_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_forklift/DESIGN.md"
  design_dir: "hard_surface_industrial_forklift"
  model_asset: "assets/M069_forklift.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M069 叉车（Forklift），类别 INDUSTRIAL，用途 WAREHOUSE_FORKLIFT，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，18000 三角面，11700 顶点，4 级 LOD
- 材质：4 槽，主色 #E0A017，贴图 2048×2048
- 尺寸：1.3 × 2.2 × 2.8 m
- 动画：3 段（DRIVE_LOOP 0-60 帧 @30fps；MAST_LIFT 61-110 帧 @30fps；TILT_ONCE 111-135 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `forklift`
- 限制：≤22500 三角面，≤2048 贴图，≤4 材质槽
