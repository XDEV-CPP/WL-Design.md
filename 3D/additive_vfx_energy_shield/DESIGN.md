---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M099"
  slug: "energy_shield"
  name_zh: "能量护盾"
  name_en: "Energy Shield"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_PROTECTIVE_BARRIER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "SPHERE"
      role: "SHELL"
      detail: "LOD0"
    - type: "TORUS"
      role: "RIM_PATTERN"
      detail: "LOD0"
    - type: "PLANE"
      role: "HEX_CELL"
      detail: "LOD0"
  triangle_budget: 900
  vertex_budget: 585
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
      base_color: "#3FA9F5"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#B8E4FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 2.4
    y: 2.6
    z: 2.4
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.92:1.00:0.92"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "IDLE_SHIMMER"
      frame_start: 0
      frame_end: 90
      fps: 60
      loop: true
    - name: "IMPACT_RIPPLE"
      frame_start: 91
      frame_end: 120
      fps: 60
      loop: false
  state_machine: "IDLE_SHIMMER_TO_IMPACT_RIPPLE_BLEND_0P2S"
  interaction_events:
    - event: "ON_HIT"
      trigger: "COLLISION_ENTER"
      response: "PLAY_IMPACT_RIPPLE"
    - event: "ON_IDLE"
      trigger: "STATE_ACTIVE"
      response: "PLAY_IDLE_SHIMMER"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 1125
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M099_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_energy_shield/DESIGN.md"
  design_dir: "additive_vfx_energy_shield"
  model_asset: "assets/M099_energy_shield.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M099 能量护盾（Energy Shield），类别 VFX_SCENE，用途 VFX_PROTECTIVE_BARRIER，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，900 三角面，585 顶点，1 级 LOD
- 材质：2 槽，主色 #3FA9F5，贴图 512×512
- 尺寸：2.4 × 2.6 × 2.4 m
- 动画：2 段（IDLE_SHIMMER 0-90 帧 @60fps；IMPACT_RIPPLE 91-120 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `energy_shield`
- 限制：≤1125 三角面，≤512 贴图，≤2 材质槽
