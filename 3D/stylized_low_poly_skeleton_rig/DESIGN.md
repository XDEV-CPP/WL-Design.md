---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M010"
  slug: "skeleton_rig"
  name_zh: "骨骼骨架"
  name_en: "Skeleton Rig"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_UNDEAD_ENEMY"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "BOX"
      role: "RIBCAGE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LONG_BONE"
      detail: "LOD0"
    - type: "SPHERE"
      role: "SKULL"
      detail: "LOD0"
    - type: "PLANE"
      role: "PELVIS"
      detail: "LOD0"
  triangle_budget: 5200
  vertex_budget: 3380
  lod_levels: 3
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BONE_IVORY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#DED6BE"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "JOINT_CARTILAGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A89F88"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "SOCKET_DARK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A2622"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.5
    y: 1.75
    z: 0.35
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.29:1.00:0.20"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "SKELETON_22_BONE"
  clip_count: 3
  clips:
    - name: "IDLE_RATTLE"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "WALK_LOOP"
      frame_start: 61
      frame_end: 120
      fps: 30
      loop: true
    - name: "COLLAPSE_ONCE"
      frame_start: 121
      frame_end: 150
      fps: 30
      loop: false
  state_machine: "IDLE_RATTLE_TO_WALK_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_SELECT"
      trigger: "POINTER_DOWN"
      response: "PLAY_IDLE_RATTLE"
    - event: "ON_DEFEAT"
      trigger: "HEALTH_EQ_0"
      response: "PLAY_COLLAPSE_ONCE"
  physics: "CAPSULE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 6500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 44
  naming_rule: "M010_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_skeleton_rig/DESIGN.md"
  design_dir: "stylized_low_poly_skeleton_rig"
  model_asset: "assets/M010_skeleton_rig.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---

## 速读

- 资产：M010 骨骼骨架（Skeleton Rig），类别 CHARACTER，用途 GAME_UNDEAD_ENEMY，风格 STYLIZED_LOW_POLY
- 几何：TRIANGULATED_ORGANIC，5200 三角面，3380 顶点，3 级 LOD
- 材质：3 槽，主色 #DED6BE，贴图 2048×2048
- 尺寸：0.5 × 1.75 × 0.35 m
- 动画：3 段（IDLE_RATTLE 0-60 帧 @30fps；WALK_LOOP 61-120 帧 @30fps；COLLAPSE_ONCE 121-150 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `skeleton_rig`
- 限制：≤6500 三角面，≤2048 贴图，≤3 材质槽
