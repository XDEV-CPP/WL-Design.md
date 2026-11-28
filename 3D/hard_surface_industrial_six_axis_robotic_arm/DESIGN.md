---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M061"
  slug: "six_axis_robotic_arm"
  name_zh: "六轴机械臂"
  name_en: "Six Axis Robotic Arm"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "FACTORY_ROBOTIC_ARM"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P0"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "BASE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "JOINT"
      detail: "LOD0"
    - type: "BOX"
      role: "LINK"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "END_EFFECTOR"
      detail: "LOD0"
  triangle_budget: 24000
  vertex_budget: 15600
  lod_levels: 4
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CAST_ALUMINUM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8C9096"
      metallic: 0.85
      roughness: 0.38
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "SAFETY_ORANGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E0A017"
      metallic: 0.1
      roughness: 0.55
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "HYDRAULIC_HOSE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.4
    y: 2.6
    z: 1.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.54:1.00:0.42"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "MECHANICAL_6_JOINT"
  clip_count: 3
  clips:
    - name: "PICK_CYCLE"
      frame_start: 0
      frame_end: 120
      fps: 30
      loop: false
    - name: "ROTATE_CYCLE"
      frame_start: 121
      frame_end: 240
      fps: 30
      loop: true
    - name: "ESTOP"
      frame_start: 241
      frame_end: 260
      fps: 30
      loop: false
  state_machine: "PICK_CYCLE_TO_ROTATE_CYCLE_BLEND_0P2S"
  interaction_events:
    - event: "ON_POWER"
      trigger: "SWITCH_ON"
      response: "PLAY_PICK_CYCLE"
    - event: "ON_ESTOP"
      trigger: "KEY_ESC"
      response: "PLAY_ESTOP"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 30000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 12
  naming_rule: "M061_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_six_axis_robotic_arm/DESIGN.md"
  design_dir: "hard_surface_industrial_six_axis_robotic_arm"
  model_asset: "assets/M061_six_axis_robotic_arm.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---
