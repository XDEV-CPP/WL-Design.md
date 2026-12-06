---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M082"
  slug: "gear_icon"
  name_zh: "齿轮图标"
  name_en: "Gear Icon"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_SETTINGS_AFFORDANCE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "TORUS"
      role: "RIM"
      detail: "LOD0"
    - type: "BOX"
      role: "TOOTH"
      detail: "LOD0"
    - type: "PLANE"
      role: "CENTER_HUB"
      detail: "LOD0"
  triangle_budget: 640
  vertex_budget: 416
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
      name: "EMISSIVE_GLOW"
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
    x: 0.16
    y: 0.16
    z: 0.03
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.19"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "ROTATE_LOOP"
      frame_start: 0
      frame_end: 120
      fps: 60
      loop: true
    - name: "ACTIVATE_POP"
      frame_start: 121
      frame_end: 150
      fps: 60
      loop: false
  state_machine: "ROTATE_LOOP_TO_ACTIVATE_POP_BLEND_0P2S"
  interaction_events:
    - event: "ON_HOVER"
      trigger: "POINTER_HOVER"
      response: "PLAY_ROTATE_LOOP"
    - event: "ON_CLICK"
      trigger: "POINTER_DOWN"
      response: "PLAY_ACTIVATE_POP"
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
  max_triangles: 800
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M082_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_gear_icon/DESIGN.md"
  design_dir: "flat_unlit_ui_gear_icon"
  model_asset: "assets/M082_gear_icon.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M082 齿轮图标（Gear Icon），类别 UI_ABSTRACT，用途 UI_SETTINGS_AFFORDANCE，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，640 三角面，416 顶点，1 级 LOD
- 材质：2 槽，主色 #2F7DF4，贴图 512×512
- 尺寸：0.16 × 0.16 × 0.03 m
- 动画：2 段（ROTATE_LOOP 0-120 帧 @60fps；ACTIVATE_POP 121-150 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `gear_icon`
- 限制：≤800 三角面，≤512 贴图，≤2 材质槽
