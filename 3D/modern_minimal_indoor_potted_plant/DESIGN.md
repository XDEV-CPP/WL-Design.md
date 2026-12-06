---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M030"
  slug: "indoor_potted_plant"
  name_zh: "室内盆栽"
  name_en: "Indoor Potted Plant"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "INTERIOR_GREENERY"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "CONE"
      role: "POT"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STEM"
      detail: "LOD0"
    - type: "PLANE"
      role: "LEAF"
      detail: "LOD0"
    - type: "SPHERE"
      role: "SOIL"
      detail: "LOD0"
  triangle_budget: 2400
  vertex_budget: 1560
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "TERRACOTTA"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B46A45"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "FOLIAGE_GREEN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4E7A3A"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "POTTING_SOIL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A2C20"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.55
    y: 1.1
    z: 0.55
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.50:1.00:0.50"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "SWAY_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
  state_machine: "SWAY_LOOP_SINGLE_STATE"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_SWAY_LOOP"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3000
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M030_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_indoor_potted_plant/DESIGN.md"
  design_dir: "modern_minimal_indoor_potted_plant"
  model_asset: "assets/M030_indoor_potted_plant.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M030 室内盆栽（Indoor Potted Plant），类别 FURNITURE，用途 INTERIOR_GREENERY，风格 MODERN_MINIMAL
- 几何：TRIANGULATED_ORGANIC，2400 三角面，1560 顶点，2 级 LOD
- 材质：3 槽，主色 #B46A45，贴图 1024×1024
- 尺寸：0.55 × 1.1 × 0.55 m
- 动画：1 段（SWAY_LOOP 0-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `indoor_potted_plant`
- 限制：≤3000 三角面，≤1024 贴图，≤3 材质槽
