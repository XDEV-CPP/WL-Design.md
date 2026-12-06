---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M084"
  slug: "loading_ring"
  name_zh: "加载环"
  name_en: "Loading Ring"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_PROGRESS_INDICATOR"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "TORUS"
      role: "TRACK"
      detail: "LOD0"
    - type: "TORUS"
      role: "PROGRESS_ARC"
      detail: "LOD0"
    - type: "PLANE"
      role: "CENTER_LABEL"
      detail: "LOD0"
  triangle_budget: 420
  vertex_budget: 273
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
      base_color: "#2F7DF4"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.18
    y: 0.18
    z: 0.02
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.11"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "SPIN_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 60
      loop: true
    - name: "COMPLETE_ONCE"
      frame_start: 91
      frame_end: 120
      fps: 60
      loop: false
  state_machine: "SPIN_LOOP_TO_COMPLETE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_LOAD"
      trigger: "STATE_LOADING"
      response: "PLAY_SPIN_LOOP"
    - event: "ON_DONE"
      trigger: "STATE_READY"
      response: "PLAY_COMPLETE_ONCE"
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
  max_triangles: 525
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M084_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_loading_ring/DESIGN.md"
  design_dir: "flat_unlit_ui_loading_ring"
  model_asset: "assets/M084_loading_ring.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M084 加载环（Loading Ring），类别 UI_ABSTRACT，用途 UI_PROGRESS_INDICATOR，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，420 三角面，273 顶点，1 级 LOD
- 材质：2 槽，主色 #3A4450，贴图 512×512
- 尺寸：0.18 × 0.18 × 0.02 m
- 动画：2 段（SPIN_LOOP 0-90 帧 @60fps；COMPLETE_ONCE 91-120 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `loading_ring`
- 限制：≤525 三角面，≤512 贴图，≤2 材质槽
