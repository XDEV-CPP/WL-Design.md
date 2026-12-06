---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M053"
  slug: "shrub_cluster"
  name_zh: "灌木丛"
  name_en: "Shrub Cluster"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_UNDERSTORY_SHRUB"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "SPHERE"
      role: "CANOPY"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STEM"
      detail: "LOD0"
    - type: "PLANE"
      role: "LEAF_CARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "GROUND_SHADOW"
      detail: "LOD0"
  triangle_budget: 3200
  vertex_budget: 2080
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "LEAF_ALPHA"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#5A7A3E"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "TWIG_BROWN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A3A28"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "SOIL_MULCH"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A2C20"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 1.8
    y: 1.2
    z: 1.7
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.67:0.94"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "WIND_RUSTLE"
      frame_start: 0
      frame_end: 70
      fps: 30
      loop: true
  state_machine: "WIND_RUSTLE_SINGLE_STATE"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_WIND_RUSTLE"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4000
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M053_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_shrub_cluster/DESIGN.md"
  design_dir: "organic_realistic_shrub_cluster"
  model_asset: "assets/M053_shrub_cluster.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M053 灌木丛（Shrub Cluster），类别 NATURE，用途 ENVIRONMENT_UNDERSTORY_SHRUB，风格 ORGANIC_REALISTIC
- 几何：CARD_BILLBOARD_VOLUME，3200 三角面，2080 顶点，2 级 LOD
- 材质：3 槽，主色 #5A7A3E，贴图 1024×1024
- 尺寸：1.8 × 1.2 × 1.7 m
- 动画：1 段（WIND_RUSTLE 0-70 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `shrub_cluster`
- 限制：≤4000 三角面，≤1024 贴图，≤3 材质槽
