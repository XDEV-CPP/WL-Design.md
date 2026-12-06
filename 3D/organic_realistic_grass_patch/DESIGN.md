---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M055"
  slug: "grass_patch"
  name_zh: "草地块"
  name_en: "Grass Patch"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_GROUND_COVER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "PLANE"
      role: "BLADE_CARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "TUFT"
      detail: "LOD0"
    - type: "PLANE"
      role: "GROUND_PLANE"
      detail: "LOD0"
  triangle_budget: 1800
  vertex_budget: 1170
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "GRASS_ALPHA"
      workflow: "PBR_ALPHA_TESTED"
      base_color: "#6A8C42"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "DRY_TIP"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0A060"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "SOIL_BASE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A3A28"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 1
    y: 0.35
    z: 1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.35:1.00"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "WIND_WAVE"
      frame_start: 0
      frame_end: 80
      fps: 30
      loop: true
  state_machine: "WIND_WAVE_SINGLE_STATE"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_WIND_WAVE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2250
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M055_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_grass_patch/DESIGN.md"
  design_dir: "organic_realistic_grass_patch"
  model_asset: "assets/M055_grass_patch.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M055 草地块（Grass Patch），类别 NATURE，用途 ENVIRONMENT_GROUND_COVER，风格 ORGANIC_REALISTIC
- 几何：CARD_BILLBOARD_VOLUME，1800 三角面，1170 顶点，2 级 LOD
- 材质：3 槽，主色 #6A8C42，贴图 1024×1024
- 尺寸：1 × 0.35 × 1 m
- 动画：1 段（WIND_WAVE 0-80 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `grass_patch`
- 限制：≤2250 三角面，≤1024 贴图，≤3 材质槽
