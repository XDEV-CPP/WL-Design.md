---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M096"
  slug: "rain_curtain"
  name_zh: "雨幕"
  name_en: "Rain Curtain"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_WEATHER_RAIN"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "PLANE"
      role: "STREAK_CARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "LAYERED_CURTAIN"
      detail: "LOD0"
    - type: "PLANE"
      role: "SPLASH_DECAL"
      detail: "LOD0"
  triangle_budget: 600
  vertex_budget: 390
  lod_levels: 1
  origin: "EMITTER_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "PARTICLE_ADDITIVE"
      workflow: "ADDITIVE_BLEND"
      base_color: "#8FB8D8"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#D8E8F4"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 10
    y: 8
    z: 0.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.80:0.02"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "RAIN_LOOP"
      frame_start: 0
      frame_end: 120
      fps: 60
      loop: true
    - name: "INTENSIFY_ONCE"
      frame_start: 121
      frame_end: 160
      fps: 60
      loop: false
  state_machine: "RAIN_LOOP_TO_INTENSIFY_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_WEATHER"
      trigger: "WEATHER_RAIN"
      response: "PLAY_RAIN_LOOP"
    - event: "ON_STORM"
      trigger: "WIND_GT_10MS"
      response: "PLAY_INTENSIFY_ONCE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 750
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M096_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_rain_curtain/DESIGN.md"
  design_dir: "additive_vfx_rain_curtain"
  model_asset: "assets/M096_rain_curtain.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M096 雨幕（Rain Curtain），类别 VFX_SCENE，用途 VFX_WEATHER_RAIN，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，600 三角面，390 顶点，1 级 LOD
- 材质：2 槽，主色 #8FB8D8，贴图 512×512
- 尺寸：10 × 8 × 0.2 m
- 动画：2 段（RAIN_LOOP 0-120 帧 @60fps；INTENSIFY_ONCE 121-160 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `rain_curtain`
- 限制：≤750 三角面，≤512 贴图，≤2 材质槽
