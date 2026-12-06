---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M086"
  slug: "radial_progress_volume"
  name_zh: "环形进度体"
  name_en: "Radial Progress Volume"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_METRIC_GAUGE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "TORUS"
      role: "OUTER_RING"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "INNER_VOLUME"
      detail: "LOD0"
    - type: "PLANE"
      role: "TICK_MARK"
      detail: "LOD0"
  triangle_budget: 860
  vertex_budget: 559
  lod_levels: 1
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "UNLIT_TRACK"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#3A4450"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_PROGRESS"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#28A86A"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.24
    y: 0.24
    z: 0.06
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.25"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "FILL_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 60
      loop: true
    - name: "RESET_ONCE"
      frame_start: 91
      frame_end: 115
      fps: 60
      loop: false
  state_machine: "FILL_LOOP_TO_RESET_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_VALUE_CHANGE"
      trigger: "METRIC_UPDATED"
      response: "PLAY_FILL_LOOP"
    - event: "ON_RESET"
      trigger: "KEY_R"
      response: "PLAY_RESET_ONCE"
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
  max_triangles: 1075
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M086_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_radial_progress_volume/DESIGN.md"
  design_dir: "flat_unlit_ui_radial_progress_volume"
  model_asset: "assets/M086_radial_progress_volume.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M086 环形进度体（Radial Progress Volume），类别 UI_ABSTRACT，用途 UI_METRIC_GAUGE，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，860 三角面，559 顶点，1 级 LOD
- 材质：2 槽，主色 #3A4450，贴图 512×512
- 尺寸：0.24 × 0.24 × 0.06 m
- 动画：2 段（FILL_LOOP 0-90 帧 @60fps；RESET_ONCE 91-115 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `radial_progress_volume`
- 限制：≤1075 三角面，≤512 贴图，≤2 材质槽
