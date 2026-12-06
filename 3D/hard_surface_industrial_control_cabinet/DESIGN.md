---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M070"
  slug: "control_cabinet"
  name_zh: "控制柜"
  name_en: "Control Cabinet"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "PLANT_CONTROL_ENCLOSURE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "ENCLOSURE"
      detail: "LOD0"
    - type: "PLANE"
      role: "DOOR_PANEL"
      detail: "LOD0"
    - type: "PLANE"
      role: "HMI_SCREEN"
      detail: "LOD0"
    - type: "BOX"
      role: "CABLE_GLAND"
      detail: "LOD0"
  triangle_budget: 4600
  vertex_budget: 2990
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "POWDER_GREY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A7E82"
      metallic: 0.5
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "STEEL_DOOR"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.8
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "EMISSIVE_HMI"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3FA9F5"
      metallic: 0
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.8
    y: 2
    z: 0.45
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.40:1.00:0.23"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "DOOR_OPEN"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "ALARM_BLINK"
      frame_start: 31
      frame_end: 90
      fps: 30
      loop: true
  state_machine: "DOOR_OPEN_TO_ALARM_BLINK_BLEND_0P2S"
  interaction_events:
    - event: "ON_SERVICE"
      trigger: "KEY_E"
      response: "PLAY_DOOR_OPEN"
    - event: "ON_ALARM"
      trigger: "FAULT_SIGNAL"
      response: "PLAY_ALARM_BLINK"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 5750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M070_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_control_cabinet/DESIGN.md"
  design_dir: "hard_surface_industrial_control_cabinet"
  model_asset: "assets/M070_control_cabinet.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M070 控制柜（Control Cabinet），类别 INDUSTRIAL，用途 PLANT_CONTROL_ENCLOSURE，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，4600 三角面，2990 顶点，3 级 LOD
- 材质：3 槽，主色 #7A7E82，贴图 2048×2048
- 尺寸：0.8 × 2 × 0.45 m
- 动画：2 段（DOOR_OPEN 0-30 帧 @30fps；ALARM_BLINK 31-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `control_cabinet`
- 限制：≤5750 三角面，≤2048 贴图，≤3 材质槽
