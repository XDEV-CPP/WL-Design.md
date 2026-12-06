---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M062"
  slug: "gear_assembly"
  name_zh: "齿轮组"
  name_en: "Gear Assembly"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "MECHANISM_GEAR_TRAIN"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "TORUS"
      role: "GEAR_RIM"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "HUB"
      detail: "LOD0"
    - type: "BOX"
      role: "TOOTH"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "AXLE_SHAFT"
      detail: "LOD0"
  triangle_budget: 8800
  vertex_budget: 5720
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "HARDENED_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A8E92"
      metallic: 0.9
      roughness: 0.32
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "LUBRICANT_FILM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3A3E42"
      metallic: 0.4
      roughness: 0.2
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BRASS_BUSHING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B99A55"
      metallic: 0.8
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.9
    y: 0.9
    z: 0.35
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.39"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "MECHANICAL_4_JOINT"
  clip_count: 2
  clips:
    - name: "MESH_ROTATION"
      frame_start: 0
      frame_end: 120
      fps: 30
      loop: true
    - name: "REVERSE_ONCE"
      frame_start: 121
      frame_end: 150
      fps: 30
      loop: false
  state_machine: "MESH_ROTATION_TO_REVERSE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_DRIVE"
      trigger: "SWITCH_ON"
      response: "PLAY_MESH_ROTATION"
    - event: "ON_REVERSE"
      trigger: "KEY_R"
      response: "PLAY_REVERSE_ONCE"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 11000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M062_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_gear_assembly/DESIGN.md"
  design_dir: "hard_surface_industrial_gear_assembly"
  model_asset: "assets/M062_gear_assembly.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M062 齿轮组（Gear Assembly），类别 INDUSTRIAL，用途 MECHANISM_GEAR_TRAIN，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，8800 三角面，5720 顶点，3 级 LOD
- 材质：3 槽，主色 #8A8E92，贴图 2048×2048
- 尺寸：0.9 × 0.9 × 0.35 m
- 动画：2 段（MESH_ROTATION 0-120 帧 @30fps；REVERSE_ONCE 121-150 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `gear_assembly`
- 限制：≤11000 三角面，≤2048 贴图，≤3 材质槽
