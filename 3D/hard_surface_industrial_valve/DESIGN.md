---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M066"
  slug: "valve"
  name_zh: "阀门"
  name_en: "Valve"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "PLANT_CONTROL_VALVE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "BODY"
      detail: "LOD0"
    - type: "TORUS"
      role: "HANDWHEEL"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STEM"
      detail: "LOD0"
    - type: "BOX"
      role: "FLANGE"
      detail: "LOD0"
  triangle_budget: 2600
  vertex_budget: 1690
  lod_levels: 2
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CAST_IRON"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A5E62"
      metallic: 0.8
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "BRASS_STEM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B99A55"
      metallic: 0.8
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "RED_HANDLE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A83232"
      metallic: 0.2
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.4
    y: 0.55
    z: 0.4
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.73:1.00:0.73"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "OPEN_TURN"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: false
    - name: "CLOSE_TURN"
      frame_start: 61
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "OPEN_TURN_TO_CLOSE_TURN_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "KEY_E"
      response: "PLAY_OPEN_TURN"
    - event: "ON_CLOSE"
      trigger: "KEY_Q"
      response: "PLAY_CLOSE_TURN"
  physics: "CYLINDER_COLLIDER"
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
  max_node_count: 8
  naming_rule: "M066_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_valve/DESIGN.md"
  design_dir: "hard_surface_industrial_valve"
  model_asset: "assets/M066_valve.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M066 阀门（Valve），类别 INDUSTRIAL，用途 PLANT_CONTROL_VALVE，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，2600 三角面，1690 顶点，2 级 LOD
- 材质：3 槽，主色 #5A5E62，贴图 2048×2048
- 尺寸：0.4 × 0.55 × 0.4 m
- 动画：2 段（OPEN_TURN 0-60 帧 @30fps；CLOSE_TURN 61-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `valve`
- 限制：≤3250 三角面，≤2048 贴图，≤3 材质槽
