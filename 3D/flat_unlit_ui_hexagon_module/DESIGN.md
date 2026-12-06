---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M088"
  slug: "hexagon_module"
  name_zh: "六边形模块"
  name_en: "Hexagon Module"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_MODULAR_TILE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "EXTRUDED_SHAPE"
      role: "HEX_FACE"
      detail: "LOD0"
    - type: "TORUS"
      role: "EDGE_BEVEL"
      detail: "LOD0"
    - type: "PLANE"
      role: "ICON_SLOT"
      detail: "LOD0"
  triangle_budget: 540
  vertex_budget: 351
  lod_levels: 1
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "UNLIT_TILE"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#4A6FA5"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_EDGE"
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
    x: 0.2
    y: 0.18
    z: 0.04
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.90:0.20"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "FLIP_ONCE"
      frame_start: 0
      frame_end: 40
      fps: 60
      loop: false
    - name: "GLOW_LOOP"
      frame_start: 41
      frame_end: 100
      fps: 60
      loop: true
  state_machine: "FLIP_ONCE_TO_GLOW_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_CLICK"
      trigger: "POINTER_DOWN"
      response: "PLAY_FLIP_ONCE"
    - event: "ON_SELECT"
      trigger: "STATE_ACTIVE"
      response: "PLAY_GLOW_LOOP"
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
  max_triangles: 675
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M088_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_hexagon_module/DESIGN.md"
  design_dir: "flat_unlit_ui_hexagon_module"
  model_asset: "assets/M088_hexagon_module.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---

## 速读

- 资产：M088 六边形模块（Hexagon Module），类别 UI_ABSTRACT，用途 UI_MODULAR_TILE，风格 FLAT_UNLIT_UI
- 几何：CLEAN_MANIFOLD_LOW_POLY，540 三角面，351 顶点，1 级 LOD
- 材质：2 槽，主色 #4A6FA5，贴图 512×512
- 尺寸：0.2 × 0.18 × 0.04 m
- 动画：2 段（FLIP_ONCE 0-40 帧 @60fps；GLOW_LOOP 41-100 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `hexagon_module`
- 限制：≤675 三角面，≤512 贴图，≤2 材质槽
