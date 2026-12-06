---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M006"
  slug: "robot_character"
  name_zh: "机器人角色"
  name_en: "Robot Character"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_BOSS_ROBOT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CHASSIS"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "JOINT"
      detail: "LOD0"
    - type: "SPHERE"
      role: "SENSOR_HEAD"
      detail: "LOD0"
    - type: "BOX"
      role: "ARM_PLATE"
      detail: "LOD0"
  triangle_budget: 16000
  vertex_budget: 10400
  lod_levels: 4
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "PAINTED_ALLOY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0B6BD"
      metallic: 0.75
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "BRUSHED_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7C8288"
      metallic: 0.9
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "EMISSIVE_LENS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3FA9F5"
      metallic: 0
      roughness: 0.2
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.7
    y: 1.95
    z: 0.55
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.36:1.00:0.28"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "ROBOT_20_JOINT"
  clip_count: 3
  clips:
    - name: "POWER_ON"
      frame_start: 0
      frame_end: 45
      fps: 30
      loop: false
    - name: "PATROL_LOOP"
      frame_start: 46
      frame_end: 120
      fps: 30
      loop: true
    - name: "SHUTDOWN"
      frame_start: 121
      frame_end: 160
      fps: 30
      loop: false
  state_machine: "POWER_ON_TO_PATROL_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_BOOT"
      trigger: "SWITCH_ON"
      response: "PLAY_POWER_ON"
    - event: "ON_HALT"
      trigger: "KEY_ESC"
      response: "PLAY_SHUTDOWN"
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
  max_material_slots: 3
  max_node_count: 40
  naming_rule: "M006_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_robot_character/DESIGN.md"
  design_dir: "stylized_low_poly_robot_character"
  model_asset: "assets/M006_robot_character.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M006 机器人角色（Robot Character），类别 CHARACTER，用途 GAME_BOSS_ROBOT，风格 STYLIZED_LOW_POLY
- 几何：MANIFOLD_HARD_SURFACE，16000 三角面，10400 顶点，4 级 LOD
- 材质：3 槽，主色 #B0B6BD，贴图 2048×2048
- 尺寸：0.7 × 1.95 × 0.55 m
- 动画：3 段（POWER_ON 0-45 帧 @30fps；PATROL_LOOP 46-120 帧 @30fps；SHUTDOWN 121-160 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `robot_character`
- 限制：≤20000 三角面，≤2048 贴图，≤3 材质槽
