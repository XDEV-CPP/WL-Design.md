---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M081"
  slug: "3d_arrow"
  name_zh: "三维箭头"
  name_en: "3D Arrow"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_NAVIGATION_AFFORDANCE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "EXTRUDED_SHAPE"
      role: "SHAFT"
      detail: "LOD0"
    - type: "CONE"
      role: "HEAD"
      detail: "LOD0"
    - type: "PLANE"
      role: "BASE_SHADOW"
      detail: "LOD0"
  triangle_budget: 320
  vertex_budget: 208
  lod_levels: 1
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "UNLIT_ACCENT"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#2F7DF4"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EDGE_GLOW"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#7FB4FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.2
    y: 0.08
    z: 0.06
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.40:0.30"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "IDLE_PULSE"
      frame_start: 0
      frame_end: 60
      fps: 60
      loop: true
    - name: "POINT_POP"
      frame_start: 61
      frame_end: 90
      fps: 60
      loop: false
  state_machine: "IDLE_PULSE_TO_POINT_POP_BLEND_0P2S"
  interaction_events:
    - event: "ON_HOVER"
      trigger: "POINTER_HOVER"
      response: "PLAY_IDLE_PULSE"
    - event: "ON_CLICK"
      trigger: "POINTER_DOWN"
      response: "PLAY_POINT_POP"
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
  max_triangles: 400
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M081_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_3d_arrow/DESIGN.md"
  design_dir: "flat_unlit_ui_3d_arrow"
  model_asset: "assets/M081_3d_arrow.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M081 三维箭头（3D Arrow），类别 UI_ABSTRACT，用途 UI_NAVIGATION_AFFORDANCE，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，320 三角面，208 顶点，1 级 LOD
- 材质：2 槽，主色 #2F7DF4，贴图 512×512
- 尺寸：0.2 × 0.08 × 0.06 m
- 动画：2 段（IDLE_PULSE 0-60 帧 @60fps；POINT_POP 61-90 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `3d_arrow`
- 限制：≤400 三角面，≤512 贴图，≤2 材质槽
