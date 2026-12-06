---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M094"
  slug: "magic_aura"
  name_zh: "魔法光环"
  name_en: "Magic Aura"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_CHARACTER_AURA"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "TORUS"
      role: "GROUND_RING"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "UPWARD_COLUMN"
      detail: "LOD0"
    - type: "PLANE"
      role: "GLYPH_CARD"
      detail: "LOD0"
  triangle_budget: 360
  vertex_budget: 234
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
      base_color: "#7F4FD8"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#C9A8FF"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 1.2
    y: 1.8
    z: 1.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.67:1.00:0.67"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "PULSE_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 60
      loop: true
    - name: "FADE_ONCE"
      frame_start: 91
      frame_end: 130
      fps: 60
      loop: false
  state_machine: "PULSE_LOOP_TO_FADE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_CAST"
      trigger: "KEY_Q"
      response: "PLAY_PULSE_LOOP"
    - event: "ON_EXPIRE"
      trigger: "DURATION_GT_5S"
      response: "PLAY_FADE_ONCE"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 450
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M094_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_magic_aura/DESIGN.md"
  design_dir: "additive_vfx_magic_aura"
  model_asset: "assets/M094_magic_aura.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M094 魔法光环（Magic Aura），类别 VFX_SCENE，用途 VFX_CHARACTER_AURA，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，360 三角面，234 顶点，1 级 LOD
- 材质：2 槽，主色 #7F4FD8，贴图 512×512
- 尺寸：1.2 × 1.8 × 1.2 m
- 动画：2 段（PULSE_LOOP 0-90 帧 @60fps；FADE_ONCE 91-130 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `magic_aura`
- 限制：≤450 三角面，≤512 贴图，≤2 材质槽
