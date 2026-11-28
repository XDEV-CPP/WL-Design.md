---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M039"
  slug: "door_frame"
  name_zh: "门框"
  name_en: "Door Frame"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "PORTAL_DOOR_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "BOX"
      role: "JAMB"
      detail: "LOD0"
    - type: "BOX"
      role: "LINTEL"
      detail: "LOD0"
    - type: "PLANE"
      role: "THRESHOLD"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "HINGE"
      detail: "LOD0"
  triangle_budget: 2200
  vertex_budget: 1430
  lod_levels: 2
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "OAK_FRAME"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7A5230"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "IRON_HINGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5C6064"
      metallic: 0.8
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "STONE_SILL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B0AA9C"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.2
    y: 2.4
    z: 0.25
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.50:1.00:0.10"
  pivot: "MODULE_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "DOOR_OPEN"
      frame_start: 0
      frame_end: 40
      fps: 30
      loop: false
    - name: "DOOR_CLOSE"
      frame_start: 41
      frame_end: 78
      fps: 30
      loop: false
  state_machine: "DOOR_OPEN_TO_DOOR_CLOSE_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "POINTER_DOWN"
      response: "PLAY_DOOR_OPEN"
    - event: "ON_CLOSE"
      trigger: "COLLISION_EXIT"
      response: "PLAY_DOOR_CLOSE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "OBJ"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M039_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_door_frame/DESIGN.md"
  design_dir: "modular_pbr_door_frame"
  model_asset: "assets/M039_door_frame.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---
