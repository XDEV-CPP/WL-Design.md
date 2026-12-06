---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M057"
  slug: "cloud_volume"
  name_zh: "云层体"
  name_en: "Cloud Volume"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ATMOSPHERE_VOLUMETRIC_CLOUD"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "SPHERE"
      role: "VOLUME"
      detail: "LOD0"
    - type: "PLANE"
      role: "BILLBOARD_LAYER"
      detail: "LOD0"
    - type: "PLANE"
      role: "SOFT_EDGE"
      detail: "LOD0"
  triangle_budget: 900
  vertex_budget: 585
  lod_levels: 1
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "CLOUD_WHITE"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#F2F4F6"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "CLOUD_SHADOW"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#C4CDD6"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 30
    y: 8
    z: 20
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.27:0.67"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "DRIFT_LOOP"
      frame_start: 0
      frame_end: 150
      fps: 30
      loop: true
    - name: "DISSIPATE_ONCE"
      frame_start: 151
      frame_end: 200
      fps: 30
      loop: false
  state_machine: "DRIFT_LOOP_TO_DISSIPATE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_DRIFT_LOOP"
    - event: "ON_CLEAR"
      trigger: "WEATHER_CLEAR"
      response: "PLAY_DISSIPATE_ONCE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 1125
  max_texture_size: 1024
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M057_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_cloud_volume/DESIGN.md"
  design_dir: "organic_realistic_cloud_volume"
  model_asset: "assets/M057_cloud_volume.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M057 云层体（Cloud Volume），类别 NATURE，用途 ATMOSPHERE_VOLUMETRIC_CLOUD，风格 ORGANIC_REALISTIC
- 几何：CARD_BILLBOARD_VOLUME，900 三角面，585 顶点，1 级 LOD
- 材质：2 槽，主色 #F2F4F6，贴图 1024×1024
- 尺寸：30 × 8 × 20 m
- 动画：2 段（DRIFT_LOOP 0-150 帧 @30fps；DISSIPATE_ONCE 151-200 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `cloud_volume`
- 限制：≤1125 三角面，≤1024 贴图，≤2 材质槽
