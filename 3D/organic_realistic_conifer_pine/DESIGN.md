---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M052"
  slug: "conifer_pine"
  name_zh: "针叶松"
  name_en: "Conifer Pine"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_CONIFER"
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
    - type: "CONE"
      role: "WHORL"
      detail: "LOD0"
    - type: "PLANE"
      role: "NEEDLE_CARD"
      detail: "LOD0"
    - type: "CONE"
      role: "LEADER"
      detail: "LOD0"
  triangle_budget: 6200
  vertex_budget: 4030
  lod_levels: 3
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BARK_GREY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B6052"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "NEEDLE_ALPHA"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#2E5A38"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "CONE_BROWN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A5A3A"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 3.1
    y: 12
    z: 3.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.26:1.00:0.26"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "WIND_SWAY"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "SNOW_LOAD"
      frame_start: 91
      frame_end: 130
      fps: 30
      loop: false
  state_machine: "WIND_SWAY_TO_SNOW_LOAD_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_WIND_SWAY"
    - event: "ON_SNOW"
      trigger: "WEATHER_SNOW"
      response: "PLAY_SNOW_LOAD"
  physics: "CAPSULE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 7750
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M052_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_conifer_pine/DESIGN.md"
  design_dir: "organic_realistic_conifer_pine"
  model_asset: "assets/M052_conifer_pine.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M052 针叶松（Conifer Pine），类别 NATURE，用途 ENVIRONMENT_CONIFER，风格 ORGANIC_REALISTIC
- 几何：TRIANGULATED_ORGANIC，6200 三角面，4030 顶点，3 级 LOD
- 材质：3 槽，主色 #6B6052，贴图 1024×1024
- 尺寸：3.1 × 12 × 3.1 m
- 动画：2 段（WIND_SWAY 0-90 帧 @30fps；SNOW_LOAD 91-130 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `conifer_pine`
- 限制：≤7750 三角面，≤1024 贴图，≤3 材质槽
