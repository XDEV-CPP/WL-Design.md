---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M051"
  slug: "broadleaf_tree"
  name_zh: "阔叶树"
  name_en: "Broadleaf Tree"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_CANOPY_TREE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P1"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "CYLINDER"
      role: "TRUNK"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "BRANCH"
      detail: "LOD0"
    - type: "PLANE"
      role: "LEAF_CARD"
      detail: "LOD0"
    - type: "SPHERE"
      role: "CANOPY"
      detail: "LOD0"
  triangle_budget: 9800
  vertex_budget: 6370
  lod_levels: 3
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BARK_BROWN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A4632"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "LEAF_ALPHA"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#4E7A3A"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "MOSS_PATCH"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B7A42"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 5.2
    y: 9.5
    z: 5.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.55:1.00:0.55"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "LEAF_3_NODE"
  clip_count: 2
  clips:
    - name: "WIND_SWAY"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "SEASON_TURN"
      frame_start: 91
      frame_end: 160
      fps: 30
      loop: false
  state_machine: "WIND_SWAY_TO_SEASON_TURN_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_WIND_SWAY"
    - event: "ON_SEASON"
      trigger: "SEASON_INDEX"
      response: "PLAY_SEASON_TURN"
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
  max_triangles: 12250
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M051_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_broadleaf_tree/DESIGN.md"
  design_dir: "organic_realistic_broadleaf_tree"
  model_asset: "assets/M051_broadleaf_tree.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M051 阔叶树（Broadleaf Tree），类别 NATURE，用途 ENVIRONMENT_CANOPY_TREE，风格 ORGANIC_REALISTIC
- 几何：TRIANGULATED_ORGANIC，9800 三角面，6370 顶点，3 级 LOD
- 材质：3 槽，主色 #5A4632，贴图 1024×1024
- 尺寸：5.2 × 9.5 × 5.2 m
- 动画：2 段（WIND_SWAY 0-90 帧 @30fps；SEASON_TURN 91-160 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `broadleaf_tree`
- 限制：≤12250 三角面，≤1024 贴图，≤3 材质槽
