---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M073"
  slug: "wireless_earbuds"
  name_zh: "无线耳机"
  name_en: "Wireless Earbuds"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_WEARABLE_AUDIO"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "SPHERE"
      role: "EARBUD"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STEM"
      detail: "LOD0"
    - type: "BOX"
      role: "CHARGING_CASE"
      detail: "LOD0"
    - type: "SPHERE"
      role: "SPEAKER_MESH"
      detail: "LOD0"
  triangle_budget: 6200
  vertex_budget: 4030
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "MATTE_POLYMER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#F0EFEA"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "SILICONE_TIP"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#D8D4CC"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "METAL_MESH"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A8E92"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.06
    y: 0.05
    z: 0.03
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.83:0.50"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "CASE_OPEN"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "PAIR_BLINK"
      frame_start: 31
      frame_end: 80
      fps: 30
      loop: true
  state_machine: "CASE_OPEN_TO_PAIR_BLINK_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "POINTER_DOWN"
      response: "PLAY_CASE_OPEN"
    - event: "ON_PAIR"
      trigger: "KEY_SPACE"
      response: "PLAY_PAIR_BLINK"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 7750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M073_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_wireless_earbuds/DESIGN.md"
  design_dir: "product_studio_cad_wireless_earbuds"
  model_asset: "assets/M073_wireless_earbuds.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M073 无线耳机（Wireless Earbuds），类别 ELECTRONICS，用途 CONSUMER_WEARABLE_AUDIO，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，6200 三角面，4030 顶点，3 级 LOD
- 材质：3 槽，主色 #F0EFEA，贴图 2048×2048
- 尺寸：0.06 × 0.05 × 0.03 m
- 动画：2 段（CASE_OPEN 0-30 帧 @30fps；PAIR_BLINK 31-80 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `wireless_earbuds`
- 限制：≤7750 三角面，≤2048 贴图，≤3 材质槽
