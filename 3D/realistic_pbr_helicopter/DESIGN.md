---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M048"
  slug: "helicopter"
  name_zh: "直升机"
  name_en: "Helicopter"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "FLIGHT_SIM_ROTORCRAFT"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P0"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "SPINDLE"
      role: "FUSELAGE"
      detail: "LOD0"
    - type: "PLANE"
      role: "MAIN_ROTOR"
      detail: "LOD0"
    - type: "PLANE"
      role: "TAIL_ROTOR"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "SKID"
      detail: "LOD0"
    - type: "PLANE"
      role: "CANOPY"
      detail: "LOD0"
  triangle_budget: 28000
  vertex_budget: 18200
  lod_levels: 4
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "MATTE_OLIVE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A5A38"
      metallic: 0.2
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "COMPOSITE_ROTOR"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A2E32"
      metallic: 0.3
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "GLASS_CANOPY"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A3A44"
      metallic: 0.1
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "ALUMINUM_SKID"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0B4B8"
      metallic: 0.85
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 12.5
    y: 3.6
    z: 12
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.29:0.96"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "AIRCRAFT_6_NODE"
  clip_count: 3
  clips:
    - name: "ROTOR_SPIN"
      frame_start: 0
      frame_end: 60
      fps: 30
      loop: true
    - name: "HOVER_LOOP"
      frame_start: 61
      frame_end: 110
      fps: 30
      loop: true
    - name: "TAIL_YAW"
      frame_start: 111
      frame_end: 140
      fps: 30
      loop: false
  state_machine: "ROTOR_SPIN_TO_HOVER_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_IGNITION"
      trigger: "SWITCH_ON"
      response: "PLAY_ROTOR_SPIN"
    - event: "ON_HOVER"
      trigger: "ALTITUDE_GT_2M"
      response: "PLAY_HOVER_LOOP"
    - event: "ON_YAW"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_TAIL_YAW"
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
  max_triangles: 35000
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 12
  naming_rule: "M048_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_helicopter/DESIGN.md"
  design_dir: "realistic_pbr_helicopter"
  model_asset: "assets/M048_helicopter.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---
