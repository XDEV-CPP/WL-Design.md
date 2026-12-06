---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M058"
  slug: "water_surface"
  name_zh: "水体面片"
  name_en: "Water Surface"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_WATER_PLANE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "SUBDIVIDED_PLANE"
  primitives:
    - type: "PLANE"
      role: "SURFACE_GRID"
      detail: "LOD0"
    - type: "PLANE"
      role: "NORMAL_MAP_LAYER"
      detail: "LOD0"
    - type: "PLANE"
      role: "FOAM_EDGE"
      detail: "LOD0"
  triangle_budget: 1200
  vertex_budget: 780
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "WATER_TRANSLUCENT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2E6A8C"
      metallic: 0.05
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "FOAM_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E8F0F2"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "DEPTH_TINT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1A4058"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 20
    y: 0.02
    z: 20
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.00:1.00"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "WAVE_LOOP"
      frame_start: 0
      frame_end: 120
      fps: 30
      loop: true
    - name: "RIPPLE_ONCE"
      frame_start: 121
      frame_end: 150
      fps: 30
      loop: false
  state_machine: "WAVE_LOOP_TO_RIPPLE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_WAVE_LOOP"
    - event: "ON_IMPACT"
      trigger: "COLLISION_ENTER"
      response: "PLAY_RIPPLE_ONCE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 1500
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M058_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_water_surface/DESIGN.md"
  design_dir: "organic_realistic_water_surface"
  model_asset: "assets/M058_water_surface.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M058 水体面片（Water Surface），类别 NATURE，用途 ENVIRONMENT_WATER_PLANE，风格 ORGANIC_REALISTIC
- 几何：SUBDIVIDED_PLANE，1200 三角面，780 顶点，2 级 LOD
- 材质：3 槽，主色 #2E6A8C，贴图 1024×1024
- 尺寸：20 × 0.02 × 20 m
- 动画：2 段（WAVE_LOOP 0-120 帧 @30fps；RIPPLE_ONCE 121-150 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `water_surface`
- 限制：≤1500 三角面，≤1024 贴图，≤3 材质槽
