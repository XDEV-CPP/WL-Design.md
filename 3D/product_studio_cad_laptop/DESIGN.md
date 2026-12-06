---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M072"
  slug: "laptop"
  name_zh: "笔记本电脑"
  name_en: "Laptop"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_PORTABLE_COMPUTE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "BASE_CHASSIS"
      detail: "LOD0"
    - type: "PLANE"
      role: "DISPLAY_LID"
      detail: "LOD0"
    - type: "BOX"
      role: "KEYBOARD_DECK"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "HINGE"
      detail: "LOD0"
  triangle_budget: 14000
  vertex_budget: 9100
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BRUSHED_ALUMINUM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A8ACB0"
      metallic: 0.85
      roughness: 0.32
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "SCREEN_GLASS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#101418"
      metallic: 0.05
      roughness: 0.08
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "KEYCAP_ABS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.32
    y: 0.22
    z: 0.22
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.69:0.69"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "LID_OPEN"
      frame_start: 0
      frame_end: 45
      fps: 30
      loop: false
    - name: "LID_CLOSE"
      frame_start: 46
      frame_end: 88
      fps: 30
      loop: false
  state_machine: "LID_OPEN_TO_LID_CLOSE_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "POINTER_DOWN"
      response: "PLAY_LID_OPEN"
    - event: "ON_CLOSE"
      trigger: "POINTER_UP"
      response: "PLAY_LID_CLOSE"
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
  max_triangles: 17500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M072_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_laptop/DESIGN.md"
  design_dir: "product_studio_cad_laptop"
  model_asset: "assets/M072_laptop.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M072 笔记本电脑（Laptop），类别 ELECTRONICS，用途 CONSUMER_PORTABLE_COMPUTE，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，14000 三角面，9100 顶点，3 级 LOD
- 材质：3 槽，主色 #A8ACB0，贴图 2048×2048
- 尺寸：0.32 × 0.22 × 0.22 m
- 动画：2 段（LID_OPEN 0-45 帧 @30fps；LID_CLOSE 46-88 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `laptop`
- 限制：≤17500 三角面，≤2048 贴图，≤3 材质槽
