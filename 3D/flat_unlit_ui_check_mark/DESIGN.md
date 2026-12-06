---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M083"
  slug: "check_mark"
  name_zh: "勾选标记"
  name_en: "Check Mark"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_CONFIRMATION_AFFORDANCE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "EXTRUDED_SHAPE"
      role: "STROKE"
      detail: "LOD0"
    - type: "PLANE"
      role: "STROKE_CAP"
      detail: "LOD0"
  triangle_budget: 180
  vertex_budget: 117
  lod_levels: 1
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "UNLIT_SUCCESS"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#28A86A"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_GLOW"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#8FE0BC"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.14
    y: 0.12
    z: 0.02
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.86:0.14"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 1
  clips:
    - name: "DRAW_ONCE"
      frame_start: 0
      frame_end: 30
      fps: 60
      loop: false
  state_machine: "DRAW_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_CONFIRM"
      trigger: "POINTER_DOWN"
      response: "PLAY_DRAW_ONCE"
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
  max_triangles: 225
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M083_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_check_mark/DESIGN.md"
  design_dir: "flat_unlit_ui_check_mark"
  model_asset: "assets/M083_check_mark.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M083 勾选标记（Check Mark），类别 UI_ABSTRACT，用途 UI_CONFIRMATION_AFFORDANCE，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，180 三角面，117 顶点，1 级 LOD
- 材质：2 槽，主色 #28A86A，贴图 512×512
- 尺寸：0.14 × 0.12 × 0.02 m
- 动画：1 段（DRAW_ONCE 0-30 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `check_mark`
- 限制：≤225 三角面，≤512 贴图，≤2 材质槽
