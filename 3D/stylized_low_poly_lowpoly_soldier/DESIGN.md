---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M003"
  slug: "lowpoly_soldier"
  name_zh: "低模士兵"
  name_en: "Low-Poly Soldier"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_ENEMY_GRUNT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_LOW_POLY"
  primitives:
    - type: "BOX"
      role: "TORSO"
      detail: "LOD0"
    - type: "BOX"
      role: "LIMB"
      detail: "LOD0"
    - type: "SPHERE"
      role: "HEAD"
      detail: "LOD0"
    - type: "BOX"
      role: "HELMET"
      detail: "LOD0"
  triangle_budget: 4200
  vertex_budget: 2730
  lod_levels: 3
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "UNIFORM_OLIVE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A5A38"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "ARMOR_PLATE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6A6E72"
      metallic: 0.6
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BOOT_LEATHER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A2A1E"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.6
    y: 1.8
    z: 0.45
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.33:1.00:0.25"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "HUMANOID_22_BONE"
  clip_count: 3
  clips:
    - name: "GUARD_IDLE"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "MARCH_LOOP"
      frame_start: 61
      frame_end: 120
      fps: 30
      loop: true
    - name: "RIFLE_AIM"
      frame_start: 121
      frame_end: 145
      fps: 30
      loop: false
  state_machine: "GUARD_IDLE_TO_MARCH_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_ALERT"
      trigger: "TRIGGER_VOLUME"
      response: "PLAY_RIFLE_AIM"
    - event: "ON_MOVE"
      trigger: "KEY_W"
      response: "PLAY_MARCH_LOOP"
  physics: "CAPSULE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 5250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 44
  naming_rule: "M003_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_lowpoly_soldier/DESIGN.md"
  design_dir: "stylized_low_poly_lowpoly_soldier"
  model_asset: "assets/M003_lowpoly_soldier.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M003 低模士兵（Low-Poly Soldier），类别 CHARACTER，用途 GAME_ENEMY_GRUNT，风格 STYLIZED_LOW_POLY
- 几何：TRIANGULATED_LOW_POLY，4200 三角面，2730 顶点，3 级 LOD
- 材质：3 槽，主色 #4A5A38，贴图 2048×2048
- 尺寸：0.6 × 1.8 × 0.45 m
- 动画：3 段（GUARD_IDLE 0-60 帧 @30fps；MARCH_LOOP 61-120 帧 @30fps；RIFLE_AIM 121-145 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `lowpoly_soldier`
- 限制：≤5250 三角面，≤2048 贴图，≤3 材质槽
