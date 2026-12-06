---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M008"
  slug: "fish_creature"
  name_zh: "鱼类生物"
  name_en: "Fish Creature"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "AMBIENT_AQUATIC_LIFE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "SPINDLE"
      role: "BODY"
      detail: "LOD0"
    - type: "PLANE"
      role: "DORSAL_FIN"
      detail: "LOD0"
    - type: "PLANE"
      role: "CAUDAL_FIN"
      detail: "LOD0"
    - type: "SPHERE"
      role: "EYE"
      detail: "LOD0"
  triangle_budget: 2800
  vertex_budget: 1820
  lod_levels: 2
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "SCALE_SILVER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9FC3D4"
      metallic: 0.25
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "FIN_TRANSLUCENT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6FA8BE"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "EYE_BLACK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#14181C"
      metallic: 0
      roughness: 0.2
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.18
    y: 0.32
    z: 0.9
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.20:0.36:1.00"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "FISH_8_BONE"
  clip_count: 2
  clips:
    - name: "SWIM_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "DART_ONCE"
      frame_start: 91
      frame_end: 115
      fps: 30
      loop: false
  state_machine: "SWIM_LOOP_TO_DART_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_WATER_ENTER"
      trigger: "COLLISION_ENTER"
      response: "PLAY_SWIM_LOOP"
    - event: "ON_STARTLE"
      trigger: "PROXIMITY_LT_1M"
      response: "PLAY_DART_ONCE"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 16
  naming_rule: "M008_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_fish_creature/DESIGN.md"
  design_dir: "stylized_low_poly_fish_creature"
  model_asset: "assets/M008_fish_creature.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M008 鱼类生物（Fish Creature），类别 CHARACTER，用途 AMBIENT_AQUATIC_LIFE，风格 STYLIZED_LOW_POLY
- 几何：TRIANGULATED_ORGANIC，2800 三角面，1820 顶点，2 级 LOD
- 材质：3 槽，主色 #9FC3D4，贴图 2048×2048
- 尺寸：0.18 × 0.32 × 0.9 m
- 动画：2 段（SWIM_LOOP 0-90 帧 @30fps；DART_ONCE 91-115 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `fish_creature`
- 限制：≤3500 三角面，≤2048 贴图，≤3 材质槽
