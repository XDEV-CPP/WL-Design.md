---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M090"
  slug: "holographic_panel"
  name_zh: "全息面板"
  name_en: "Holographic Panel"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_HUD_CONTAINER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "PLANE"
      role: "PANEL_FACE"
      detail: "LOD0"
    - type: "TORUS"
      role: "FRAME_EDGE"
      detail: "LOD0"
    - type: "PLANE"
      role: "SCANLINE"
      detail: "LOD0"
    - type: "BOX"
      role: "DATA_SLOT"
      detail: "LOD0"
  triangle_budget: 1400
  vertex_budget: 910
  lod_levels: 2
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "UNLIT_HOLO"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#2E6A8C"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_SCAN"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#7FD8F0"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_03"
      name: "EMISSIVE_TEXT"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#C4F0FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.6
    y: 0.4
    z: 0.02
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.67:0.03"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "SCAN_LOOP"
      frame_start: 0
      frame_end: 120
      fps: 60
      loop: true
    - name: "DEPLOY_ONCE"
      frame_start: 121
      frame_end: 160
      fps: 60
      loop: false
  state_machine: "SCAN_LOOP_TO_DEPLOY_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "KEY_H"
      response: "PLAY_DEPLOY_ONCE"
    - event: "ON_IDLE"
      trigger: "STATE_ACTIVE"
      response: "PLAY_SCAN_LOOP"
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
  max_triangles: 1750
  max_texture_size: 512
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M090_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_holographic_panel/DESIGN.md"
  design_dir: "flat_unlit_ui_holographic_panel"
  model_asset: "assets/M090_holographic_panel.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M090 全息面板（Holographic Panel），类别 UI_ABSTRACT，用途 UI_HUD_CONTAINER，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，1400 三角面，910 顶点，2 级 LOD
- 材质：3 槽，主色 #2E6A8C，贴图 512×512
- 尺寸：0.6 × 0.4 × 0.02 m
- 动画：2 段（SCAN_LOOP 0-120 帧 @60fps；DEPLOY_ONCE 121-160 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `holographic_panel`
- 限制：≤1750 三角面，≤512 贴图，≤3 材质槽
