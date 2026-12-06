---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M074"
  slug: "mechanical_keyboard"
  name_zh: "机械键盘"
  name_en: "Mechanical Keyboard"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_INPUT_PERIPHERAL"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CASE"
      detail: "LOD0"
    - type: "BOX"
      role: "KEYCAP"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "SWITCH_STEM"
      detail: "LOD0"
    - type: "PLANE"
      role: "USB_CABLE"
      detail: "LOD0"
  triangle_budget: 12000
  vertex_budget: 7800
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "ABS_KEYCAP"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E4E2DC"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "ALUMINUM_PLATE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.85
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "RGB_EMISSIVE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7F4FD8"
      metallic: 0
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.44
    y: 0.035
    z: 0.14
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.08:0.32"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "KEY_PRESS"
      frame_start: 0
      frame_end: 20
      fps: 30
      loop: false
    - name: "RGB_CYCLE"
      frame_start: 21
      frame_end: 120
      fps: 30
      loop: true
  state_machine: "KEY_PRESS_TO_RGB_CYCLE_BLEND_0P2S"
  interaction_events:
    - event: "ON_TYPE"
      trigger: "KEY_ANY"
      response: "PLAY_KEY_PRESS"
    - event: "ON_LIGHTING"
      trigger: "KEY_L"
      response: "PLAY_RGB_CYCLE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 15000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M074_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_mechanical_keyboard/DESIGN.md"
  design_dir: "product_studio_cad_mechanical_keyboard"
  model_asset: "assets/M074_mechanical_keyboard.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M074 机械键盘（Mechanical Keyboard），类别 ELECTRONICS，用途 CONSUMER_INPUT_PERIPHERAL，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，12000 三角面，7800 顶点，3 级 LOD
- 材质：3 槽，主色 #E4E2DC，贴图 2048×2048
- 尺寸：0.44 × 0.035 × 0.14 m
- 动画：2 段（KEY_PRESS 0-20 帧 @30fps；RGB_CYCLE 21-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `mechanical_keyboard`
- 限制：≤15000 三角面，≤2048 贴图，≤3 材质槽
