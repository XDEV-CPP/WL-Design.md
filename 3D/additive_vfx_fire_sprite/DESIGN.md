---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M091"
  slug: "fire_sprite"
  name_zh: "火焰片"
  name_en: "Fire Sprite"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_COMBUSTION_SPRITE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "PLANE"
      role: "BILLBOARD"
      detail: "LOD0"
    - type: "PLANE"
      role: "FLIPBOOK_FRAME"
      detail: "LOD0"
    - type: "SPHERE"
      role: "HEAT_VOLUME"
      detail: "LOD0"
  triangle_budget: 120
  vertex_budget: 78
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
      base_color: "#FF8A2B"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#FFD8A0"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.8
    y: 1.4
    z: 0.05
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.57:1.00:0.04"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "BURN_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 60
      loop: true
    - name: "IGNITE_ONCE"
      frame_start: 61
      frame_end: 90
      fps: 60
      loop: false
  state_machine: "BURN_LOOP_TO_IGNITE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_SPAWN"
      trigger: "EMITTER_TRIGGER"
      response: "PLAY_IGNITE_ONCE"
    - event: "ON_SUSTAIN"
      trigger: "DURATION_GT_1S"
      response: "PLAY_BURN_LOOP"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 150
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M091_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_fire_sprite/DESIGN.md"
  design_dir: "additive_vfx_fire_sprite"
  model_asset: "assets/M091_fire_sprite.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M091 火焰片（Fire Sprite），类别 VFX_SCENE，用途 VFX_COMBUSTION_SPRITE，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，120 三角面，78 顶点，1 级 LOD
- 材质：2 槽，主色 #FF8A2B，贴图 512×512
- 尺寸：0.8 × 1.4 × 0.05 m
- 动画：2 段（BURN_LOOP 0-60 帧 @60fps；IGNITE_ONCE 61-90 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `fire_sprite`
- 限制：≤150 三角面，≤512 贴图，≤2 材质槽
