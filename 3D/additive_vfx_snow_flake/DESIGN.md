---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M097"
  slug: "snow_flake"
  name_zh: "雪花片"
  name_en: "Snow Flake"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_WEATHER_SNOW"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "PLANE"
      role: "FLAKE_CARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "DRIFT_LAYER"
      detail: "LOD0"
  triangle_budget: 180
  vertex_budget: 117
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
      base_color: "#FFFFFF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#E4F0FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 6
    y: 6
    z: 0.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.02"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 1
  clips:
    - name: "FALL_LOOP"
      frame_start: 0
      frame_end: 150
      fps: 60
      loop: true
  state_machine: "FALL_LOOP_SINGLE_STATE"
  interaction_events:
    - event: "ON_WEATHER"
      trigger: "WEATHER_SNOW"
      response: "PLAY_FALL_LOOP"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 225
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M097_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_snow_flake/DESIGN.md"
  design_dir: "additive_vfx_snow_flake"
  model_asset: "assets/M097_snow_flake.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M097 雪花片（Snow Flake），类别 VFX_SCENE，用途 VFX_WEATHER_SNOW，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，180 三角面，117 顶点，1 级 LOD
- 材质：2 槽，主色 #FFFFFF，贴图 512×512
- 尺寸：6 × 6 × 0.1 m
- 动画：1 段（FALL_LOOP 0-150 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `snow_flake`
- 限制：≤225 三角面，≤512 贴图，≤2 材质槽
