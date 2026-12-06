---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M009"
  slug: "insect_mech"
  name_zh: "昆虫机甲"
  name_en: "Insect Mech"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_BOSS_MECH"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "THORAX"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LEG"
      detail: "LOD0"
    - type: "CONE"
      role: "MANDIBLE"
      detail: "LOD0"
    - type: "PLANE"
      role: "WING_PLATE"
      detail: "LOD0"
  triangle_budget: 14500
  vertex_budget: 9425
  lod_levels: 3
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CHITIN_PLATE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3B4A3F"
      metallic: 0.7
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "HYDRAULIC_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A9096"
      metallic: 0.9
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "WARNING_ORANGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E07A1F"
      metallic: 0.1
      roughness: 0.55
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.2
    y: 0.85
    z: 1.6
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.75:0.53:1.00"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "INSECT_16_BONE"
  clip_count: 3
  clips:
    - name: "CRAWL_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "WING_DEPLOY"
      frame_start: 91
      frame_end: 130
      fps: 30
      loop: false
    - name: "STRIKE_ONCE"
      frame_start: 131
      frame_end: 155
      fps: 30
      loop: false
  state_machine: "CRAWL_LOOP_TO_WING_DEPLOY_BLEND_0P2S"
  interaction_events:
    - event: "ON_MOVE"
      trigger: "AXIS_VERTICAL"
      response: "PLAY_CRAWL_LOOP"
    - event: "ON_ATTACK"
      trigger: "KEY_SPACE"
      response: "PLAY_STRIKE_ONCE"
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
  max_triangles: 18125
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 32
  naming_rule: "M009_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_insect_mech/DESIGN.md"
  design_dir: "stylized_low_poly_insect_mech"
  model_asset: "assets/M009_insect_mech.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M009 昆虫机甲（Insect Mech），类别 CHARACTER，用途 GAME_BOSS_MECH，风格 STYLIZED_LOW_POLY
- 几何：MANIFOLD_HARD_SURFACE，14500 三角面，9425 顶点，3 级 LOD
- 材质：3 槽，主色 #3B4A3F，贴图 2048×2048
- 尺寸：1.2 × 0.85 × 1.6 m
- 动画：3 段（CRAWL_LOOP 0-90 帧 @30fps；WING_DEPLOY 91-130 帧 @30fps；STRIKE_ONCE 131-155 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `insect_mech`
- 限制：≤18125 三角面，≤2048 贴图，≤3 材质槽
