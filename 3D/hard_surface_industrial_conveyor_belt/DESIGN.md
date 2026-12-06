---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M065"
  slug: "conveyor_belt"
  name_zh: "传送带"
  name_en: "Conveyor Belt"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "FACTORY_CONVEYOR"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "PLANE"
      role: "BELT_SURFACE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "ROLLER"
      detail: "LOD0"
    - type: "BOX"
      role: "FRAME"
      detail: "LOD0"
    - type: "BOX"
      role: "SIDE_GUARD"
      detail: "LOD0"
  triangle_budget: 7600
  vertex_budget: 4940
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "RUBBER_BELT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "POWDER_FRAME"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A4E52"
      metallic: 0.7
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "STEEL_ROLLER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.85
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 6
    y: 0.9
    z: 1.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.15:0.20"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "MECHANICAL_4_JOINT"
  clip_count: 2
  clips:
    - name: "BELT_RUN"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "JAM_STOP"
      frame_start: 91
      frame_end: 110
      fps: 30
      loop: false
  state_machine: "BELT_RUN_TO_JAM_STOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_START"
      trigger: "SWITCH_ON"
      response: "PLAY_BELT_RUN"
    - event: "ON_JAM"
      trigger: "LOAD_GT_500KG"
      response: "PLAY_JAM_STOP"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 9500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M065_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_conveyor_belt/DESIGN.md"
  design_dir: "hard_surface_industrial_conveyor_belt"
  model_asset: "assets/M065_conveyor_belt.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M065 传送带（Conveyor Belt），类别 INDUSTRIAL，用途 FACTORY_CONVEYOR，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，7600 三角面，4940 顶点，3 级 LOD
- 材质：3 槽，主色 #22262A，贴图 2048×2048
- 尺寸：6 × 0.9 × 1.2 m
- 动画：2 段（BELT_RUN 0-90 帧 @30fps；JAM_STOP 91-110 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `conveyor_belt`
- 限制：≤9500 三角面，≤2048 贴图，≤3 材质槽
