---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M001"
  slug: "humanoid_hero_base"
  name_zh: "人形主角基础体"
  name_en: "Humanoid Hero Base"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_PLAYABLE_HERO"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "CAPSULE"
      role: "TORSO"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LIMB"
      detail: "LOD0"
    - type: "SPHERE"
      role: "HEAD"
      detail: "LOD0"
    - type: "BOX"
      role: "PELVIS"
      detail: "LOD0"
  triangle_budget: 12000
  vertex_budget: 7800
  lod_levels: 3
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "SKIN_BASE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C89B7B"
      metallic: 0
      roughness: 0.65
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "FABRIC_BASE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A4A6B"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "LEATHER_TRIM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B4A2F"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.62
    y: 1.78
    z: 0.42
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.35:1.00:0.24"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "HUMANOID_22_BONE"
  clip_count: 3
  clips:
    - name: "IDLE_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "WALK_LOOP"
      frame_start: 61
      frame_end: 120
      fps: 30
      loop: true
    - name: "ATTACK_01"
      frame_start: 121
      frame_end: 150
      fps: 30
      loop: false
  state_machine: "IDLE_LOOP_TO_WALK_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_SELECT"
      trigger: "POINTER_DOWN"
      response: "PLAY_IDLE_LOOP"
    - event: "ON_ATTACK"
      trigger: "KEY_SPACE"
      response: "PLAY_ATTACK_01"
  physics: "CAPSULE_COLLIDER"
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
  max_node_count: 44
  naming_rule: "M001_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_humanoid_hero_base/DESIGN.md"
  design_dir: "stylized_low_poly_humanoid_hero_base"
  model_asset: "assets/M001_humanoid_hero_base.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M001 人形主角基础体（Humanoid Hero Base），类别 CHARACTER，用途 GAME_PLAYABLE_HERO，风格 STYLIZED_LOW_POLY
- 几何：QUAD_DOMINANT_MANIFOLD，12000 三角面，7800 顶点，3 级 LOD
- 材质：3 槽，主色 #C89B7B，贴图 2048×2048
- 尺寸：0.62 × 1.78 × 0.42 m
- 动画：3 段（IDLE_LOOP 0-60 帧 @30fps；WALK_LOOP 61-120 帧 @30fps；ATTACK_01 121-150 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `humanoid_hero_base`
- 限制：≤15000 三角面，≤2048 贴图，≤3 材质槽
