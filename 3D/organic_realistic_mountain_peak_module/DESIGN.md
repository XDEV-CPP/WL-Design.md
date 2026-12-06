---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M056"
  slug: "mountain_peak_module"
  name_zh: "山峰模块"
  name_en: "Mountain Peak Module"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "TERRAIN_ALPINE_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P0"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "POLYHEDRON"
      role: "PEAK"
      detail: "LOD0"
    - type: "PLANE"
      role: "RIDGE"
      detail: "LOD0"
    - type: "PLANE"
      role: "SCREE_SLOPE"
      detail: "LOD0"
    - type: "PLANE"
      role: "SNOW_CAP"
      detail: "LOD0"
  triangle_budget: 22000
  vertex_budget: 14300
  lod_levels: 4
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "ROCK_STRATA"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A7870"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "SNOW_ALBEDO"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#EDEEEA"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "SCREE_GRAVEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A857A"
      metallic: 0
      roughness: 0.94
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 60
    y: 42
    z: 60
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.70:1.00"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "STATIC"
      frame_start: 0
      frame_end: 1
      fps: 30
      loop: false
  state_machine: "STATIC_SINGLE_STATE"
  interaction_events:
    - event: "ON_STREAM_IN"
      trigger: "DISTANCE_LT_200M"
      response: "PLAY_STATIC"
  physics: "MESH_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 27500
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M056_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_mountain_peak_module/DESIGN.md"
  design_dir: "organic_realistic_mountain_peak_module"
  model_asset: "assets/M056_mountain_peak_module.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M056 山峰模块（Mountain Peak Module），类别 NATURE，用途 TERRAIN_ALPINE_MODULE，风格 ORGANIC_REALISTIC
- 几何：TRIANGULATED_ORGANIC，22000 三角面，14300 顶点，4 级 LOD
- 材质：3 槽，主色 #7A7870，贴图 1024×1024
- 尺寸：60 × 42 × 60 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `mountain_peak_module`
- 限制：≤27500 三角面，≤1024 贴图，≤3 材质槽
