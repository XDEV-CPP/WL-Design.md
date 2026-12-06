---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M078"
  slug: "digital_camera"
  name_zh: "数码相机"
  name_en: "Digital Camera"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_IMAGING_DEVICE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "BODY"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LENS_BARREL"
      detail: "LOD0"
    - type: "SPHERE"
      role: "LENS_GLASS"
      detail: "LOD0"
    - type: "BOX"
      role: "GRIP"
      detail: "LOD0"
  triangle_budget: 11000
  vertex_budget: 7150
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "MAGNESIUM_ALLOY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A3E42"
      metallic: 0.7
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "LEATHERETTE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "OPTICAL_GLASS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A3A44"
      metallic: 0.05
      roughness: 0.08
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.13
    y: 0.09
    z: 0.08
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.69:0.62"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "ZOOM_EXTEND"
      frame_start: 0
      frame_end: 36
      fps: 30
      loop: false
    - name: "SHUTTER_ONCE"
      frame_start: 37
      frame_end: 52
      fps: 30
      loop: false
  state_machine: "ZOOM_EXTEND_TO_SHUTTER_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_ZOOM"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_ZOOM_EXTEND"
    - event: "ON_CAPTURE"
      trigger: "POINTER_DOWN"
      response: "PLAY_SHUTTER_ONCE"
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
  max_triangles: 13750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M078_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_digital_camera/DESIGN.md"
  design_dir: "product_studio_cad_digital_camera"
  model_asset: "assets/M078_digital_camera.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M078 数码相机（Digital Camera），类别 ELECTRONICS，用途 CONSUMER_IMAGING_DEVICE，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，11000 三角面，7150 顶点，3 级 LOD
- 材质：3 槽，主色 #3A3E42，贴图 2048×2048
- 尺寸：0.13 × 0.09 × 0.08 m
- 动画：2 段（ZOOM_EXTEND 0-36 帧 @30fps；SHUTTER_ONCE 37-52 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `digital_camera`
- 限制：≤13750 三角面，≤2048 贴图，≤3 材质槽
