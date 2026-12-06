---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M092"
  slug: "smoke_volume"
  name_zh: "烟雾体"
  name_en: "Smoke Volume"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_PARTICLE_SMOKE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "SPHERE"
      role: "VOLUME"
      detail: "LOD0"
    - type: "PLANE"
      role: "SOFT_CARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "DENSITY_LAYER"
      detail: "LOD0"
  triangle_budget: 240
  vertex_budget: 156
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
      base_color: "#9AA0A4"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#D8DCE0"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 2
    y: 3
    z: 0.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.67:1.00:0.03"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "PLUME_LOOP"
      frame_start: 0
      frame_end: 120
      fps: 60
      loop: true
    - name: "DISSIPATE_ONCE"
      frame_start: 121
      frame_end: 170
      fps: 60
      loop: false
  state_machine: "PLUME_LOOP_TO_DISSIPATE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_EMIT"
      trigger: "EMITTER_TRIGGER"
      response: "PLAY_PLUME_LOOP"
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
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
  max_triangles: 300
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M092_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_smoke_volume/DESIGN.md"
  design_dir: "additive_vfx_smoke_volume"
  model_asset: "assets/M092_smoke_volume.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M092 烟雾体（Smoke Volume），类别 VFX_SCENE，用途 VFX_PARTICLE_SMOKE，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，240 三角面，156 顶点，1 级 LOD
- 材质：2 槽，主色 #9AA0A4，贴图 512×512
- 尺寸：2 × 3 × 0.1 m
- 动画：2 段（PLUME_LOOP 0-120 帧 @60fps；DISSIPATE_ONCE 121-170 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `smoke_volume`
- 限制：≤300 三角面，≤512 贴图，≤2 材质槽
