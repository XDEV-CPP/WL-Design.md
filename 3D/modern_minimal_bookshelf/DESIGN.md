---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M024"
  slug: "bookshelf"
  name_zh: "书架"
  name_en: "Bookshelf"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "STORAGE_SHELVING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CARCASS"
      detail: "LOD0"
    - type: "PLANE"
      role: "SHELF"
      detail: "LOD0"
    - type: "BOX"
      role: "BOOK_BLOCK"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "DOWEL"
      detail: "LOD0"
  triangle_budget: 4100
  vertex_budget: 2665
  lod_levels: 3
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BIRCH_PLY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#D2B98C"
      metallic: 0
      roughness: 0.72
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "PAINT_MATTE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E4E2DC"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BOOK_SPINES"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B4A5A"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.9
    y: 2
    z: 0.32
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.45:1.00:0.16"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "SLIDE_ONCE"
      frame_start: 0
      frame_end: 26
      fps: 30
      loop: false
  state_machine: "SLIDE_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_SLIDE"
      trigger: "POINTER_DOWN"
      response: "PLAY_SLIDE_ONCE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 5125
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M024_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_bookshelf/DESIGN.md"
  design_dir: "modern_minimal_bookshelf"
  model_asset: "assets/M024_bookshelf.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M024 书架（Bookshelf），类别 FURNITURE，用途 STORAGE_SHELVING，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，4100 三角面，2665 顶点，3 级 LOD
- 材质：3 槽，主色 #D2B98C，贴图 1024×1024
- 尺寸：0.9 × 2 × 0.32 m
- 动画：1 段（SLIDE_ONCE 0-26 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `bookshelf`
- 限制：≤5125 三角面，≤1024 贴图，≤3 材质槽
