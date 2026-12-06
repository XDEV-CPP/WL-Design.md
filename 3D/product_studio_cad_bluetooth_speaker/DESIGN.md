---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M079"
  slug: "bluetooth_speaker"
  name_zh: "蓝牙音箱"
  name_en: "Bluetooth Speaker"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_AUDIO_SPEAKER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "ENCLOSURE"
      detail: "LOD0"
    - type: "PLANE"
      role: "DRIVER_GRILLE"
      detail: "LOD0"
    - type: "BOX"
      role: "CONTROL_STRIP"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "PASSIVE_RADIATOR"
      detail: "LOD0"
  triangle_budget: 5200
  vertex_budget: 3380
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "FABRIC_MESH"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A6066"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "ANODIZED_EDGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A4E55"
      metallic: 0.8
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "LED_EMISSIVE"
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
    x: 0.2
    y: 0.08
    z: 0.08
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.40:0.40"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "BASS_PULSE"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "PAIR_BLINK"
      frame_start: 61
      frame_end: 100
      fps: 30
      loop: false
  state_machine: "BASS_PULSE_TO_PAIR_BLINK_BLEND_0P2S"
  interaction_events:
    - event: "ON_PLAY"
      trigger: "SWITCH_ON"
      response: "PLAY_BASS_PULSE"
    - event: "ON_PAIR"
      trigger: "KEY_SPACE"
      response: "PLAY_PAIR_BLINK"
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
  max_triangles: 6500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M079_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_bluetooth_speaker/DESIGN.md"
  design_dir: "product_studio_cad_bluetooth_speaker"
  model_asset: "assets/M079_bluetooth_speaker.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M079 蓝牙音箱（Bluetooth Speaker），类别 ELECTRONICS，用途 CONSUMER_AUDIO_SPEAKER，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，5200 三角面，3380 顶点，3 级 LOD
- 材质：3 槽，主色 #5A6066，贴图 2048×2048
- 尺寸：0.2 × 0.08 × 0.08 m
- 动画：2 段（BASS_PULSE 0-60 帧 @30fps；PAIR_BLINK 61-100 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `bluetooth_speaker`
- 限制：≤6500 三角面，≤2048 贴图，≤3 材质槽
