---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M071"
  slug: "smartphone"
  name_zh: "智能手机"
  name_en: "Smartphone"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_PRODUCT_HERO_SHOT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "ROUNDED_BOX"
      role: "ENCLOSURE"
      detail: "LOD0"
    - type: "PLANE"
      role: "SCREEN"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "CAMERA_LENS"
      detail: "LOD0"
    - type: "BOX"
      role: "SIDE_BUTTON"
      detail: "LOD0"
  triangle_budget: 9800
  vertex_budget: 6370
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "ANODIZED_TITANIUM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A4E55"
      metallic: 0.8
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "SCREEN_GLASS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#101418"
      metallic: 0.05
      roughness: 0.08
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "OLED_EMISSIVE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3FA9F5"
      metallic: 0
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.075
    y: 0.155
    z: 0.008
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.48:1.00:0.05"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "SCREEN_ON"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "BUTTON_PRESS"
      frame_start: 31
      frame_end: 45
      fps: 30
      loop: false
  state_machine: "SCREEN_ON_TO_BUTTON_PRESS_BLEND_0P2S"
  interaction_events:
    - event: "ON_POWER"
      trigger: "SWITCH_ON"
      response: "PLAY_SCREEN_ON"
    - event: "ON_CLICK"
      trigger: "POINTER_DOWN"
      response: "PLAY_BUTTON_PRESS"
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
  max_triangles: 12250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M071_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_smartphone/DESIGN.md"
  design_dir: "product_studio_cad_smartphone"
  model_asset: "assets/M071_smartphone.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M071 智能手机（Smartphone），类别 ELECTRONICS，用途 CONSUMER_PRODUCT_HERO_SHOT，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，9800 三角面，6370 顶点，3 级 LOD
- 材质：3 槽，主色 #4A4E55，贴图 2048×2048
- 尺寸：0.075 × 0.155 × 0.008 m
- 动画：2 段（SCREEN_ON 0-30 帧 @30fps；BUTTON_PRESS 31-45 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `smartphone`
- 限制：≤12250 三角面，≤2048 贴图，≤3 材质槽
