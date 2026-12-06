---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M007"
  slug: "cartoon_mascot"
  name_zh: "卡通吉祥物"
  name_en: "Cartoon Mascot"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "BRAND_MASCOT_ASSET"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_LOW_POLY"
  primitives:
    - type: "SPHERE"
      role: "BODY"
      detail: "LOD0"
    - type: "SPHERE"
      role: "HEAD"
      detail: "LOD0"
    - type: "CAPSULE"
      role: "ARM"
      detail: "LOD0"
    - type: "CONE"
      role: "EAR"
      detail: "LOD0"
  triangle_budget: 2600
  vertex_budget: 1690
  lod_levels: 2
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "PLUSH_PRIMARY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#F2A03C"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "PLUSH_SECONDARY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#FFFFFF"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "EYE_GLOSS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1A1A1A"
      metallic: 0
      roughness: 0.15
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.85
    y: 1.1
    z: 0.7
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.77:1.00:0.64"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "MASCOT_10_BONE"
  clip_count: 2
  clips:
    - name: "WAVE_LOOP"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "JUMP_ONCE"
      frame_start: 61
      frame_end: 90
      fps: 30
      loop: false
  state_machine: "WAVE_LOOP_TO_JUMP_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_HOVER"
      trigger: "POINTER_HOVER"
      response: "PLAY_WAVE_LOOP"
    - event: "ON_CLICK"
      trigger: "POINTER_DOWN"
      response: "PLAY_JUMP_ONCE"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 20
  naming_rule: "M007_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_cartoon_mascot/DESIGN.md"
  design_dir: "stylized_low_poly_cartoon_mascot"
  model_asset: "assets/M007_cartoon_mascot.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M007 卡通吉祥物（Cartoon Mascot），类别 CHARACTER，用途 BRAND_MASCOT_ASSET，风格 STYLIZED_LOW_POLY
- 几何：TRIANGULATED_LOW_POLY，2600 三角面，1690 顶点，2 级 LOD
- 材质：3 槽，主色 #F2A03C，贴图 2048×2048
- 尺寸：0.85 × 1.1 × 0.7 m
- 动画：2 段（WAVE_LOOP 0-60 帧 @30fps；JUMP_ONCE 61-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `cartoon_mascot`
- 限制：≤3250 三角面，≤2048 贴图，≤3 材质槽
