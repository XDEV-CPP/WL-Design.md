---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M040"
  slug: "window_frame"
  name_zh: "窗框"
  name_en: "Window Frame"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "FENESTRATION_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "BOX"
      role: "FRAME"
      detail: "LOD0"
    - type: "PLANE"
      role: "GLAZING"
      detail: "LOD0"
    - type: "BOX"
      role: "MULLION"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "HANDLE"
      detail: "LOD0"
  triangle_budget: 2600
  vertex_budget: 1690
  lod_levels: 2
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "PAINTED_PINE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E4E0D6"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "GLASS_CLEAR"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A8C4CC"
      metallic: 0.05
      roughness: 0.1
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BRASS_FITTING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B99A55"
      metallic: 0.8
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.4
    y: 1.4
    z: 0.18
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.13"
  pivot: "MODULE_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "CASEMENT_OPEN"
      frame_start: 0
      frame_end: 36
      fps: 30
      loop: false
    - name: "CASEMENT_CLOSE"
      frame_start: 37
      frame_end: 70
      fps: 30
      loop: false
  state_machine: "CASEMENT_OPEN_TO_CASEMENT_CLOSE_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "POINTER_DOWN"
      response: "PLAY_CASEMENT_OPEN"
    - event: "ON_CLOSE"
      trigger: "POINTER_UP"
      response: "PLAY_CASEMENT_CLOSE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "OBJ"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M040_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_window_frame/DESIGN.md"
  design_dir: "modular_pbr_window_frame"
  model_asset: "assets/M040_window_frame.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M040 窗框（Window Frame），类别 ARCHITECTURE，用途 FENESTRATION_MODULE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，2600 三角面，1690 顶点，2 级 LOD
- 材质：3 槽，主色 #E4E0D6，贴图 2048×2048
- 尺寸：1.4 × 1.4 × 0.18 m
- 动画：2 段（CASEMENT_OPEN 0-36 帧 @30fps；CASEMENT_CLOSE 37-70 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `window_frame`
- 限制：≤3250 三角面，≤2048 贴图，≤3 材质槽
