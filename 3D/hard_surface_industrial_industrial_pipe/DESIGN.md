---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M063"
  slug: "industrial_pipe"
  name_zh: "工业管道"
  name_en: "Industrial Pipe"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "PLANT_PROCESS_PIPING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "PIPE_RUN"
      detail: "LOD0"
    - type: "TORUS"
      role: "FLANGE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "ELBOW"
      detail: "LOD0"
    - type: "BOX"
      role: "VALVE_BODY"
      detail: "LOD0"
  triangle_budget: 4200
  vertex_budget: 2730
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "GALVANIZED_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "INSULATION_FOAM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#D8D2C0"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "GASKET_RUBBER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.45
    y: 4
    z: 0.45
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.11:1.00:0.11"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "FLOW_PULSE"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "VALVE_TURN"
      frame_start: 91
      frame_end: 120
      fps: 30
      loop: false
  state_machine: "FLOW_PULSE_TO_VALVE_TURN_BLEND_0P2S"
  interaction_events:
    - event: "ON_FLOW"
      trigger: "SWITCH_ON"
      response: "PLAY_FLOW_PULSE"
    - event: "ON_SHUTOFF"
      trigger: "KEY_E"
      response: "PLAY_VALVE_TURN"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 5250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M063_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_industrial_pipe/DESIGN.md"
  design_dir: "hard_surface_industrial_industrial_pipe"
  model_asset: "assets/M063_industrial_pipe.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M063 工业管道（Industrial Pipe），类别 INDUSTRIAL，用途 PLANT_PROCESS_PIPING，风格 HARD_SURFACE_INDUSTRIAL
- 几何：MANIFOLD_HARD_SURFACE，4200 三角面，2730 顶点，3 级 LOD
- 材质：3 槽，主色 #9AA0A4，贴图 2048×2048
- 尺寸：0.45 × 4 × 0.45 m
- 动画：2 段（FLOW_PULSE 0-90 帧 @30fps；VALVE_TURN 91-120 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `industrial_pipe`
- 限制：≤5250 三角面，≤2048 贴图，≤3 材质槽
