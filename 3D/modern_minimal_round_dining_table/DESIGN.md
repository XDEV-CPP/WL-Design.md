---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M027"
  slug: "round_dining_table"
  name_zh: "圆餐桌"
  name_en: "Round Dining Table"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "DINING_TABLE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "TOP"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "PEDESTAL"
      detail: "LOD0"
    - type: "BOX"
      role: "BASE_FOOT"
      detail: "LOD0"
    - type: "TORUS"
      role: "EDGE_TRIM"
      detail: "LOD0"
  triangle_budget: 3600
  vertex_budget: 2340
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "WALNUT_TOP"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B4A2F"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "MATTE_BLACK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#26282B"
      metallic: 0.2
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BRASS_INLAY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B99A55"
      metallic: 0.8
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.3
    y: 0.75
    z: 1.3
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.58:1.00"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "LEAF_EXTEND"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
  state_machine: "LEAF_EXTEND_SINGLE_STATE"
  interaction_events:
    - event: "ON_EXTEND"
      trigger: "KEY_E"
      response: "PLAY_LEAF_EXTEND"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4500
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M027_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_round_dining_table/DESIGN.md"
  design_dir: "modern_minimal_round_dining_table"
  model_asset: "assets/M027_round_dining_table.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M027 圆餐桌（Round Dining Table），类别 FURNITURE，用途 DINING_TABLE，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，3600 三角面，2340 顶点，2 级 LOD
- 材质：3 槽，主色 #6B4A2F，贴图 1024×1024
- 尺寸：1.3 × 0.75 × 1.3 m
- 动画：1 段（LEAF_EXTEND 0-30 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `round_dining_table`
- 限制：≤4500 三角面，≤1024 贴图，≤3 材质槽
