---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M095"
  slug: "shockwave_ring"
  name_zh: "冲击波环"
  name_en: "Shockwave Ring"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_EXPLOSION_SHOCKWAVE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "TORUS"
      role: "EXPANDING_RING"
      detail: "LOD0"
    - type: "PLANE"
      role: "DISTORTION_PLANE"
      detail: "LOD0"
  triangle_budget: 200
  vertex_budget: 130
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
      base_color: "#FF6A2B"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#FFD0A8"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 3
    y: 0.2
    z: 3
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.07:1.00"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 1
  clips:
    - name: "EXPAND_ONCE"
      frame_start: 0
      frame_end: 40
      fps: 60
      loop: false
  state_machine: "EXPAND_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_DETONATE"
      trigger: "TRIGGER_VOLUME"
      response: "PLAY_EXPAND_ONCE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 250
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M095_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_shockwave_ring/DESIGN.md"
  design_dir: "additive_vfx_shockwave_ring"
  model_asset: "assets/M095_shockwave_ring.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M095 冲击波环（Shockwave Ring），类别 VFX_SCENE，用途 VFX_EXPLOSION_SHOCKWAVE，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，200 三角面，130 顶点，1 级 LOD
- 材质：2 槽，主色 #FF6A2B，贴图 512×512
- 尺寸：3 × 0.2 × 3 m
- 动画：1 段（EXPAND_ONCE 0-40 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `shockwave_ring`
- 限制：≤250 三角面，≤512 贴图，≤2 材质槽
