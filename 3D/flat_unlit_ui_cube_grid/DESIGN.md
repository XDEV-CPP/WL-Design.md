---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M085"
  slug: "cube_grid"
  name_zh: "立方体网格"
  name_en: "Cube Grid"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_DATA_VISUALIZATION"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "BOX"
      role: "CELL"
      detail: "LOD0"
    - type: "BOX"
      role: "AXIS_MARKER"
      detail: "LOD0"
    - type: "PLANE"
      role: "GRID_PLANE"
      detail: "LOD0"
  triangle_budget: 1200
  vertex_budget: 780
  lod_levels: 2
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "UNLIT_CELL"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#4A6FA5"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_HIGHLIGHT"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#8FB4FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_03"
      name: "GRID_LINE"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#2A3440"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.4
    y: 0.3
    z: 0.3
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.75:0.75"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "SORT_LOOP"
      frame_start: 0
      frame_end: 120
      fps: 60
      loop: true
    - name: "FOCUS_ONCE"
      frame_start: 121
      frame_end: 150
      fps: 60
      loop: false
  state_machine: "SORT_LOOP_TO_FOCUS_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_HOVER"
      trigger: "POINTER_HOVER"
      response: "PLAY_FOCUS_ONCE"
    - event: "ON_UPDATE"
      trigger: "DATA_CHANGED"
      response: "PLAY_SORT_LOOP"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 1500
  max_texture_size: 512
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M085_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_cube_grid/DESIGN.md"
  design_dir: "flat_unlit_ui_cube_grid"
  model_asset: "assets/M085_cube_grid.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M085 立方体网格（Cube Grid），类别 UI_ABSTRACT，用途 UI_DATA_VISUALIZATION，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，1200 三角面，780 顶点，2 级 LOD
- 材质：3 槽，主色 #4A6FA5，贴图 512×512
- 尺寸：0.4 × 0.3 × 0.3 m
- 动画：2 段（SORT_LOOP 0-120 帧 @60fps；FOCUS_ONCE 121-150 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `cube_grid`
- 限制：≤1500 三角面，≤512 贴图，≤3 材质槽
