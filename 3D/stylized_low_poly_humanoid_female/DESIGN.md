---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M002"
  slug: "humanoid_female"
  name_zh: "人形女性角色"
  name_en: "Humanoid Female Character"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_COMPANION_NPC"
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
    - type: "CONE"
      role: "SKIRT"
      detail: "LOD0"
  triangle_budget: 13500
  vertex_budget: 8775
  lod_levels: 3
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "SILK_DRESS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8C3A5B"
      metallic: 0
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "SKIN_BASE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#D8A98C"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "HAIR_STRAND"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2B211B"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.55
    y: 1.68
    z: 0.38
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.33:1.00:0.23"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "HUMANOID_22_BONE"
  clip_count: 3
  clips:
    - name: "IDLE_BREATH"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "RUN_LOOP"
      frame_start: 91
      frame_end: 150
      fps: 30
      loop: true
    - name: "TURN_180"
      frame_start: 151
      frame_end: 175
      fps: 30
      loop: false
  state_machine: "IDLE_BREATH_TO_RUN_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_SELECT"
      trigger: "POINTER_DOWN"
      response: "PLAY_IDLE_BREATH"
    - event: "ON_SPRINT"
      trigger: "KEY_SHIFT"
      response: "PLAY_RUN_LOOP"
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
  max_triangles: 16875
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 44
  naming_rule: "M002_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_humanoid_female/DESIGN.md"
  design_dir: "stylized_low_poly_humanoid_female"
  model_asset: "assets/M002_humanoid_female.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M002 人形女性角色（Humanoid Female Character），类别 CHARACTER，用途 GAME_COMPANION_NPC，风格 STYLIZED_LOW_POLY
- 几何：QUAD_DOMINANT_MANIFOLD，13500 三角面，8775 顶点，3 级 LOD
- 材质：3 槽，主色 #8C3A5B，贴图 2048×2048
- 尺寸：0.55 × 1.68 × 0.38 m
- 动画：3 段（IDLE_BREATH 0-90 帧 @30fps；RUN_LOOP 91-150 帧 @30fps；TURN_180 151-175 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `humanoid_female`
- 限制：≤16875 三角面，≤2048 贴图，≤3 材质槽
