---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M089"
  slug: "data_bar"
  name_zh: "数据柱"
  name_en: "Data Bar"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_CHART_ELEMENT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "BOX"
      role: "BAR_BODY"
      detail: "LOD0"
    - type: "PLANE"
      role: "CAP_FACE"
      detail: "LOD0"
    - type: "PLANE"
      role: "BASELINE"
      detail: "LOD0"
  triangle_budget: 300
  vertex_budget: 195
  lod_levels: 1
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "UNLIT_SERIES_A"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#2F7DF4"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_CAP"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#8FB4FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.06
    y: 0.3
    z: 0.06
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.20:1.00:0.20"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "GROW_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 60
      loop: true
    - name: "SHRINK_ONCE"
      frame_start: 61
      frame_end: 90
      fps: 60
      loop: false
  state_machine: "GROW_LOOP_TO_SHRINK_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_DATA_UPDATE"
      trigger: "METRIC_UPDATED"
      response: "PLAY_GROW_LOOP"
    - event: "ON_CLEAR"
      trigger: "KEY_C"
      response: "PLAY_SHRINK_ONCE"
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
  max_triangles: 375
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M089_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_data_bar/DESIGN.md"
  design_dir: "flat_unlit_ui_data_bar"
  model_asset: "assets/M089_data_bar.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M089 数据柱（Data Bar），类别 UI_ABSTRACT，用途 UI_CHART_ELEMENT，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，300 三角面，195 顶点，1 级 LOD
- 材质：2 槽，主色 #2F7DF4，贴图 512×512
- 尺寸：0.06 × 0.3 × 0.06 m
- 动画：2 段（GROW_LOOP 0-60 帧 @60fps；SHRINK_ONCE 61-90 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `data_bar`
- 限制：≤375 三角面，≤512 贴图，≤2 材质槽
