---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M093"
  slug: "particle_burst"
  name_zh: "粒子爆发"
  name_en: "Particle Burst"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_IMPACT_BURST"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "SPHERE"
      role: "EMITTER_CORE"
      detail: "LOD0"
    - type: "PLANE"
      role: "SPARK_CARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "SHOCK_RING"
      detail: "LOD0"
  triangle_budget: 480
  vertex_budget: 312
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
      base_color: "#FFC44A"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#FFF0C4"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 1.5
    y: 1.5
    z: 1.5
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:1.00"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 1
  clips:
    - name: "BURST_ONCE"
      frame_start: 0
      frame_end: 45
      fps: 60
      loop: false
  state_machine: "BURST_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_IMPACT"
      trigger: "COLLISION_ENTER"
      response: "PLAY_BURST_ONCE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 600
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M093_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_particle_burst/DESIGN.md"
  design_dir: "additive_vfx_particle_burst"
  model_asset: "assets/M093_particle_burst.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M093 粒子爆发（Particle Burst），类别 VFX_SCENE，用途 VFX_IMPACT_BURST，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，480 三角面，312 顶点，1 级 LOD
- 材质：2 槽，主色 #FFC44A，贴图 512×512
- 尺寸：1.5 × 1.5 × 1.5 m
- 动画：1 段（BURST_ONCE 0-45 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `particle_burst`
- 限制：≤600 三角面，≤512 贴图，≤2 材质槽
