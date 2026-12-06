---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M064"
  slug: "storage_tank"
  name_zh: "储罐"
  name_en: "Storage Tank"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "PLANT_STORAGE_VESSEL"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "SHELL"
      detail: "LOD0"
    - type: "SPHERE"
      role: "DOME_HEAD"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "NOZZLE"
      detail: "LOD0"
    - type: "BOX"
      role: "LADDER"
      detail: "LOD0"
  triangle_budget: 12000
  vertex_budget: 7800
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "STAINLESS_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0B4B8"
      metallic: 0.9
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "INSULATION_CLAD"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C4C8C8"
      metallic: 0.7
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "HAZARD_STRIPE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E0A017"
      metallic: 0.1
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 4
    y: 6.5
    z: 4
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.62:1.00:0.62"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "FILL_CYCLE"
      frame_start: 0
      frame_end: 120
      fps: 30
      loop: false
    - name: "VENT_ONCE"
      frame_start: 121
      frame_end: 150
      fps: 30
      loop: false
  state_machine: "FILL_CYCLE_TO_VENT_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_FILL"
      trigger: "SWITCH_ON"
      response: "PLAY_FILL_CYCLE"
    - event: "ON_OVERPRESSURE"
      trigger: "PRESSURE_GT_8BAR"
      response: "PLAY_VENT_ONCE"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 15000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M064_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_storage_tank/DESIGN.md"
  design_dir: "hard_surface_industrial_storage_tank"
  model_asset: "assets/M064_storage_tank.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M064 储罐（Storage Tank），类别 INDUSTRIAL，用途 PLANT_STORAGE_VESSEL，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，12000 三角面，7800 顶点，3 级 LOD
- 材质：3 槽，主色 #B0B4B8，贴图 2048×2048
- 尺寸：4 × 6.5 × 4 m
- 动画：2 段（FILL_CYCLE 0-120 帧 @30fps；VENT_ONCE 121-150 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `storage_tank`
- 限制：≤15000 三角面，≤2048 贴图，≤3 材质槽
