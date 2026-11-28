---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M004"
  slug: "quadruped_wolf"
  name_zh: "四足狼"
  name_en: "Quadruped Wolf"
  style: "STYLIZED_LOW_POLY"
  style_slug: "stylized_low_poly"
  category_code: "C01"
  category: "CHARACTER"
purpose:
  primary_use: "GAME_WILD_PREDATOR"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "CAPSULE"
      role: "TORSO"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LEG"
      detail: "LOD0"
    - type: "CONE"
      role: "HEAD"
      detail: "LOD0"
    - type: "PLANE"
      role: "TAIL"
      detail: "LOD0"
  triangle_budget: 7800
  vertex_budget: 5070
  lod_levels: 3
  origin: "FOOT_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "FUR_GREY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A7F86"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "FUR_DARK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3E4247"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "CLAW_KERATIN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C9C4B4"
      metallic: 0
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.55
    y: 0.9
    z: 1.35
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.41:0.67:1.00"
  pivot: "FOOT_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "QUADRUPED_18_BONE"
  clip_count: 3
  clips:
    - name: "IDLE_STAND"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "GALLOP_LOOP"
      frame_start: 61
      frame_end: 120
      fps: 30
      loop: true
    - name: "HOWL_ONCE"
      frame_start: 121
      frame_end: 160
      fps: 30
      loop: false
  state_machine: "IDLE_STAND_TO_GALLOP_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_PROXIMITY"
      trigger: "DISTANCE_LT_5M"
      response: "PLAY_HOWL_ONCE"
    - event: "ON_CHASE"
      trigger: "TRIGGER_VOLUME"
      response: "PLAY_GALLOP_LOOP"
  physics: "CAPSULE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 9750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 36
  naming_rule: "M004_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/stylized_low_poly_quadruped_wolf/DESIGN.md"
  design_dir: "stylized_low_poly_quadruped_wolf"
  model_asset: "assets/M004_quadruped_wolf.glb"
  manifest: "manifest.yaml"
  category_code: "C01"
---
