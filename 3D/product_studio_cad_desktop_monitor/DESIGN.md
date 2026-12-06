---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M077"
  slug: "desktop_monitor"
  name_zh: "桌面显示器"
  name_en: "Desktop Monitor"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_PRO_DISPLAY"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "PLANE"
      role: "PANEL"
      detail: "LOD0"
    - type: "BOX"
      role: "BEZEL"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STAND"
      detail: "LOD0"
    - type: "BOX"
      role: "VESA_MOUNT"
      detail: "LOD0"
  triangle_budget: 7400
  vertex_budget: 4810
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "MATTE_BEZEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "IPS_PANEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#101418"
      metallic: 0.05
      roughness: 0.08
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "BRUSHED_STAND"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.85
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.62
    y: 0.42
    z: 0.18
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.68:0.29"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "STAND_TILT"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "POWER_ON"
      frame_start: 31
      frame_end: 60
      fps: 30
      loop: false
  state_machine: "STAND_TILT_TO_POWER_ON_BLEND_0P2S"
  interaction_events:
    - event: "ON_ADJUST"
      trigger: "AXIS_VERTICAL"
      response: "PLAY_STAND_TILT"
    - event: "ON_POWER"
      trigger: "SWITCH_ON"
      response: "PLAY_POWER_ON"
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
  max_triangles: 9250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M077_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_desktop_monitor/DESIGN.md"
  design_dir: "product_studio_cad_desktop_monitor"
  model_asset: "assets/M077_desktop_monitor.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M077 桌面显示器（Desktop Monitor），类别 ELECTRONICS，用途 CONSUMER_PRO_DISPLAY，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，7400 三角面，4810 顶点，3 级 LOD
- 材质：3 槽，主色 #22262A，贴图 2048×2048
- 尺寸：0.62 × 0.42 × 0.18 m
- 动画：2 段（STAND_TILT 0-30 帧 @30fps；POWER_ON 31-60 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `desktop_monitor`
- 限制：≤9250 三角面，≤2048 贴图，≤3 材质槽
