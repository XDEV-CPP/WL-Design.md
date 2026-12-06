---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M025"
  slug: "double_bed"
  name_zh: "双人床"
  name_en: "Double Bed"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "BEDROOM_FURNISHING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "BOX"
      role: "FRAME"
      detail: "LOD0"
    - type: "BOX"
      role: "MATTRESS"
      detail: "LOD0"
    - type: "BOX"
      role: "HEADBOARD"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LEG"
      detail: "LOD0"
  triangle_budget: 5800
  vertex_budget: 3770
  lod_levels: 3
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "FABRIC_BEIGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#D6C9B4"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "OAK_FRAME"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A67A4A"
      metallic: 0
      roughness: 0.68
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "LINEN_PILLOW"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#F0EBE0"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.6
    y: 0.55
    z: 2.05
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.78:0.27:1.00"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "SHEET_SETTLE"
      frame_start: 0
      frame_end: 28
      fps: 30
      loop: false
  state_machine: "SHEET_SETTLE_SINGLE_STATE"
  interaction_events:
    - event: "ON_LIE"
      trigger: "COLLISION_ENTER"
      response: "PLAY_SHEET_SETTLE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 7250
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M025_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_double_bed/DESIGN.md"
  design_dir: "modern_minimal_double_bed"
  model_asset: "assets/M025_double_bed.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M025 双人床（Double Bed），类别 FURNITURE，用途 BEDROOM_FURNISHING，风格 MODERN_MINIMAL
- 几何：QUAD_DOMINANT_MANIFOLD，5800 三角面，3770 顶点，3 级 LOD
- 材质：3 槽，主色 #D6C9B4，贴图 1024×1024
- 尺寸：1.6 × 0.55 × 2.05 m
- 动画：1 段（SHEET_SETTLE 0-28 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `double_bed`
- 限制：≤7250 三角面，≤1024 贴图，≤3 材质槽
