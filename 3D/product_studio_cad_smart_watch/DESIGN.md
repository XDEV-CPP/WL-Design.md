---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M076"
  slug: "smart_watch"
  name_zh: "智能手表"
  name_en: "Smart Watch"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_WEARABLE_DISPLAY"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "ROUNDED_BOX"
      role: "WATCH_CASE"
      detail: "LOD0"
    - type: "PLANE"
      role: "AMOLED_SCREEN"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "CROWN"
      detail: "LOD0"
    - type: "PLANE"
      role: "STRAP"
      detail: "LOD0"
  triangle_budget: 5400
  vertex_budget: 3510
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "POLISHED_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B8BCC0"
      metallic: 0.9
      roughness: 0.25
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "AMOLED_GLASS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#101418"
      metallic: 0.05
      roughness: 0.08
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "FLUORO_STRAP"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A4A5A"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.04
    y: 0.05
    z: 0.012
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.80:1.00:0.24"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "SCREEN_WAKE"
      frame_start: 0
      frame_end: 24
      fps: 30
      loop: false
    - name: "HEARTBEAT_PULSE"
      frame_start: 25
      frame_end: 80
      fps: 30
      loop: true
  state_machine: "SCREEN_WAKE_TO_HEARTBEAT_PULSE_BLEND_0P2S"
  interaction_events:
    - event: "ON_RAISE"
      trigger: "GYRO_SIGNAL"
      response: "PLAY_SCREEN_WAKE"
    - event: "ON_MEASURE"
      trigger: "KEY_H"
      response: "PLAY_HEARTBEAT_PULSE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 6750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M076_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_smart_watch/DESIGN.md"
  design_dir: "product_studio_cad_smart_watch"
  model_asset: "assets/M076_smart_watch.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M076 智能手表（Smart Watch），类别 ELECTRONICS，用途 CONSUMER_WEARABLE_DISPLAY，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，5400 三角面，3510 顶点，3 级 LOD
- 材质：3 槽，主色 #B8BCC0，贴图 2048×2048
- 尺寸：0.04 × 0.05 × 0.012 m
- 动画：2 段（SCREEN_WAKE 0-24 帧 @30fps；HEARTBEAT_PULSE 25-80 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `smart_watch`
- 限制：≤6750 三角面，≤2048 贴图，≤3 材质槽
