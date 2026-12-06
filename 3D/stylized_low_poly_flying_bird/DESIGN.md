---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M005"
  slug: "flying_bird"
  name_zh: "飞行鸟类"
  name_en: "Flying Bird"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "AMBIENT_FLYING_WILDLIFE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "SPHERE"
      role: "BODY"
      detail: "LOD0"
    - type: "PLANE"
      role: "WING"
      detail: "LOD0"
    - type: "CONE"
      role: "BEAK"
      detail: "LOD0"
    - type: "PLANE"
      role: "TAIL_FEATHER"
      detail: "LOD0"
  triangle_budget: 3200
  vertex_budget: 2080
  lod_levels: 2
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "FEATHER_BLUE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3E6EA8"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "FEATHER_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E8E4DA"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BEAK_KERATIN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#D8A23A"
      metallic: 0
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.62
    y: 0.28
    z: 0.48
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.45:0.77"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "AVIAN_12_BONE"
  clip_count: 3
  clips:
    - name: "GLIDE_LOOP"
      frame_start: 0
      frame_end: 80
      fps: 30
      loop: true
    - name: "FLAP_LOOP"
      frame_start: 81
      frame_end: 110
      fps: 30
      loop: true
    - name: "LAND_ONCE"
      frame_start: 111
      frame_end: 140
      fps: 30
      loop: false
  state_machine: "GLIDE_LOOP_TO_FLAP_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_SPAWN"
      trigger: "EMITTER_TRIGGER"
      response: "PLAY_GLIDE_LOOP"
    - event: "ON_TAKEOFF"
      trigger: "KEY_SPACE"
      response: "PLAY_FLAP_LOOP"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 24
  naming_rule: "M005_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_flying_bird/DESIGN.md"
  design_dir: "stylized_low_poly_flying_bird"
  model_asset: "assets/M005_flying_bird.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M005 飞行鸟类（Flying Bird），类别 CHARACTER，用途 AMBIENT_FLYING_WILDLIFE，风格 STYLIZED_LOW_POLY
- 几何：TRIANGULATED_ORGANIC，3200 三角面，2080 顶点，2 级 LOD
- 材质：3 槽，主色 #3E6EA8，贴图 2048×2048
- 尺寸：0.62 × 0.28 × 0.48 m
- 动画：3 段（GLIDE_LOOP 0-80 帧 @30fps；FLAP_LOOP 81-110 帧 @30fps；LAND_ONCE 111-140 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `flying_bird`
- 限制：≤4000 三角面，≤2048 贴图，≤3 材质槽
