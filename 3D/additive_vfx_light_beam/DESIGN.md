---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M098"
  slug: "light_beam"
  name_zh: "光柱"
  name_en: "Light Beam"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_VOLUMETRIC_LIGHT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "CYLINDER"
      role: "BEAM_VOLUME"
      detail: "LOD0"
    - type: "CONE"
      role: "BEAM_FALLOFF"
      detail: "LOD0"
    - type: "PLANE"
      role: "DUST_MOTE"
      detail: "LOD0"
  triangle_budget: 160
  vertex_budget: 104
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
      base_color: "#FFE3A8"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
    - id: "MAT_02"
      name: "SOFT_MASK"
      workflow: "ADDITIVE_BLEND"
      base_color: "#FFF6DC"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_ALPHA_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_ATLAS_FLIPBOOK"
  texture_channels: "BASE_COLOR_ALPHA_EMISSIVE"
dimensions:
  bounding_box:
    x: 1
    y: 8
    z: 1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.13:1.00:0.13"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "EMITTER_1_NODE"
  clip_count: 2
  clips:
    - name: "SHIMMER_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 60
      loop: true
    - name: "FADE_ONCE"
      frame_start: 91
      frame_end: 120
      fps: 60
      loop: false
  state_machine: "SHIMMER_LOOP_TO_FADE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_ENABLE"
      trigger: "SWITCH_ON"
      response: "PLAY_SHIMMER_LOOP"
    - event: "ON_DISABLE"
      trigger: "SWITCH_OFF"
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
  max_triangles: 200
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M098_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_light_beam/DESIGN.md"
  design_dir: "additive_vfx_light_beam"
  model_asset: "assets/M098_light_beam.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M098 光柱（Light Beam），类别 VFX_SCENE，用途 VFX_VOLUMETRIC_LIGHT，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，160 三角面，104 顶点，1 级 LOD
- 材质：2 槽，主色 #FFE3A8，贴图 512×512
- 尺寸：1 × 8 × 1 m
- 动画：2 段（SHIMMER_LOOP 0-90 帧 @60fps；FADE_ONCE 91-120 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `light_beam`
- 限制：≤200 三角面，≤512 贴图，≤2 材质槽
