---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M080"
  slug: "desk_lamp"
  name_zh: "台灯"
  name_en: "Desk Lamp"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_TASK_LIGHTING"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "BASE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "ARM"
      detail: "LOD0"
    - type: "CONE"
      role: "SHADE"
      detail: "LOD0"
    - type: "SPHERE"
      role: "LED_MODULE"
      detail: "LOD0"
  triangle_budget: 4800
  vertex_budget: 3120
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "POWDER_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#EDEBE6"
      metallic: 0
      roughness: 0.65
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "BRUSHED_ALUMINUM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A8ACB0"
      metallic: 0.85
      roughness: 0.32
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "LED_EMISSIVE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#FFE3A8"
      metallic: 0
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.22
    y: 0.48
    z: 0.22
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.46:1.00:0.46"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "ARM_SWIVEL"
      frame_start: 0
      frame_end: 36
      fps: 30
      loop: false
    - name: "DIM_LOOP"
      frame_start: 37
      frame_end: 90
      fps: 30
      loop: true
  state_machine: "ARM_SWIVEL_TO_DIM_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_ADJUST"
      trigger: "POINTER_DRAG"
      response: "PLAY_ARM_SWIVEL"
    - event: "ON_DIM"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_DIM_LOOP"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 6000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M080_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_desk_lamp/DESIGN.md"
  design_dir: "product_studio_cad_desk_lamp"
  model_asset: "assets/M080_desk_lamp.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M080 台灯（Desk Lamp），类别 ELECTRONICS，用途 CONSUMER_TASK_LIGHTING，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，4800 三角面，3120 顶点，3 级 LOD
- 材质：3 槽，主色 #EDEBE6，贴图 2048×2048
- 尺寸：0.22 × 0.48 × 0.22 m
- 动画：2 段（ARM_SWIVEL 0-36 帧 @30fps；DIM_LOOP 37-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `desk_lamp`
- 限制：≤6000 三角面，≤2048 贴图，≤3 材质槽
