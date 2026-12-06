---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M100"
  slug: "ground_decal"
  name_zh: "地面标记"
  name_en: "Ground Decal"
  style: "ADDITIVE_VFX"
  style_slug: "additive_vfx"
  category_code: "C10"
  category: "VFX_SCENE"
purpose:
  primary_use: "VFX_TERRAIN_DECAL"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "ADDITIVE_BLEND"
  priority: "P2"
geometry:
  topology: "CARD_BILLBOARD_VOLUME"
  primitives:
    - type: "PLANE"
      role: "DECAL_QUAD"
      detail: "LOD0"
    - type: "TORUS"
      role: "OUTLINE"
      detail: "LOD0"
  triangle_budget: 90
  vertex_budget: 59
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
    x: 1.2
    y: 0.01
    z: 1.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.01:1.00"
  pivot: "EMITTER_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "FADE_ONCE"
      frame_start: 0
      frame_end: 40
      fps: 60
      loop: false
  state_machine: "FADE_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_TIMER"
      trigger: "DURATION_GT_3S"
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
  max_triangles: 113
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M100_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/additive_vfx_ground_decal/DESIGN.md"
  design_dir: "additive_vfx_ground_decal"
  model_asset: "assets/M100_ground_decal.glb"
  manifest: "manifest.yaml"
  category_code: "C10"
---

## 速读

- 资产：M100 地面标记（Ground Decal），类别 VFX_SCENE，用途 VFX_TERRAIN_DECAL，风格 ADDITIVE_VFX
- 几何：CARD_BILLBOARD_VOLUME，90 三角面，59 顶点，1 级 LOD
- 材质：2 槽，主色 #FF8A2B，贴图 512×512
- 尺寸：1.2 × 0.01 × 1.2 m
- 动画：1 段（FADE_ONCE 0-40 帧 @60fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `ground_decal`
- 限制：≤113 三角面，≤512 贴图，≤2 材质槽
