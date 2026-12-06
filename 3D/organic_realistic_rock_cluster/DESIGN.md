---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M054"
  slug: "rock_cluster"
  name_zh: "岩石组"
  name_en: "Rock Cluster"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_ROCK_FORMATION"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "POLYHEDRON"
      role: "BOULDER"
      detail: "LOD0"
    - type: "POLYHEDRON"
      role: "SLAB"
      detail: "LOD0"
    - type: "PLANE"
      role: "CREVICE"
      detail: "LOD0"
    - type: "PLANE"
      role: "GROUND_CONTACT"
      detail: "LOD0"
  triangle_budget: 4600
  vertex_budget: 2990
  lod_levels: 3
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "GRANITE_GREY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A8A86"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "LICHEN_GREEN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B7A4E"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "SHADOW_OCCLUSION"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A3D3C"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 2.8
    y: 1.6
    z: 2.4
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.57:0.86"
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
      trigger: "DISTANCE_LT_20M"
      response: "PLAY_STATIC"
  physics: "MESH_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 5750
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M054_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_rock_cluster/DESIGN.md"
  design_dir: "organic_realistic_rock_cluster"
  model_asset: "assets/M054_rock_cluster.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M054 岩石组（Rock Cluster），类别 NATURE，用途 ENVIRONMENT_ROCK_FORMATION，风格 ORGANIC_REALISTIC
- 几何：TRIANGULATED_ORGANIC，4600 三角面，2990 顶点，3 级 LOD
- 材质：3 槽，主色 #8A8A86，贴图 1024×1024
- 尺寸：2.8 × 1.6 × 2.4 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `rock_cluster`
- 限制：≤5750 三角面，≤1024 贴图，≤3 材质槽
