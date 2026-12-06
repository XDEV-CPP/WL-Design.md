---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M067"
  slug: "motor_housing"
  name_zh: "电机外壳"
  name_en: "Motor Housing"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "INDUSTRIAL_MOTOR_CASING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "STATOR_SHELL"
      detail: "LOD0"
    - type: "PLANE"
      role: "COOLING_FIN"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "SHAFT"
      detail: "LOD0"
    - type: "BOX"
      role: "TERMINAL_BOX"
      detail: "LOD0"
  triangle_budget: 5800
  vertex_budget: 3770
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "DIECAST_ALLOY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8C9096"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "PAINT_GREY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A6066"
      metallic: 0.3
      roughness: 0.55
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "COPPER_WINDING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B87333"
      metallic: 0.85
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.7
    y: 0.65
    z: 1.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.64:0.59:1.00"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "ROTOR_SPIN"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "THERMAL_STOP"
      frame_start: 91
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "ROTOR_SPIN_TO_THERMAL_STOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_POWER"
      trigger: "SWITCH_ON"
      response: "PLAY_ROTOR_SPIN"
    - event: "ON_OVERHEAT"
      trigger: "TEMP_GT_90C"
      response: "PLAY_THERMAL_STOP"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 7250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M067_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_motor_housing/DESIGN.md"
  design_dir: "hard_surface_industrial_motor_housing"
  model_asset: "assets/M067_motor_housing.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M067 电机外壳（Motor Housing），类别 INDUSTRIAL，用途 INDUSTRIAL_MOTOR_CASING，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，5800 三角面，3770 顶点，3 级 LOD
- 材质：3 槽，主色 #8C9096，贴图 2048×2048
- 尺寸：0.7 × 0.65 × 1.1 m
- 动画：2 段（ROTOR_SPIN 0-90 帧 @30fps；THERMAL_STOP 91-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `motor_housing`
- 限制：≤7250 三角面，≤2048 贴图，≤3 材质槽
