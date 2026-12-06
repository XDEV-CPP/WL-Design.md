---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M059"
  slug: "palm_tree"
  name_zh: "棕榈树"
  name_en: "Palm Tree"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_TROPICAL_PALM"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "CYLINDER"
      role: "TRUNK"
      detail: "LOD0"
    - type: "PLANE"
      role: "FROND"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "COCONUT"
      detail: "LOD0"
    - type: "PLANE"
      role: "CROWN"
      detail: "LOD0"
  triangle_budget: 5400
  vertex_budget: 3510
  lod_levels: 3
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BARK_RINGED"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A6244"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "FROND_ALPHA"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#4E8A3A"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "COCONUT_HUSK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B4A2F"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 4.2
    y: 8.5
    z: 4.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.49:1.00:0.49"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "LEAF_3_NODE"
  clip_count: 2
  clips:
    - name: "FROND_SWAY"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "FRUIT_DROP"
      frame_start: 91
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "FROND_SWAY_TO_FRUIT_DROP_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_FROND_SWAY"
    - event: "ON_MATURE"
      trigger: "SEASON_INDEX"
      response: "PLAY_FRUIT_DROP"
  physics: "CAPSULE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 6750
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M059_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_palm_tree/DESIGN.md"
  design_dir: "organic_realistic_palm_tree"
  model_asset: "assets/M059_palm_tree.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M059 棕榈树（Palm Tree），类别 NATURE，用途 ENVIRONMENT_TROPICAL_PALM，风格 ORGANIC_REALISTIC
- 几何：TRIANGULATED_ORGANIC，5400 三角面，3510 顶点，3 级 LOD
- 材质：3 槽，主色 #7A6244，贴图 1024×1024
- 尺寸：4.2 × 8.5 × 4.2 m
- 动画：2 段（FROND_SWAY 0-90 帧 @30fps；FRUIT_DROP 91-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `palm_tree`
- 限制：≤6750 三角面，≤1024 贴图，≤3 材质槽
