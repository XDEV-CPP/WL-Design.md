---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M015"
  slug: "torch"
  name_zh: "火把"
  name_en: "Torch"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "PLACEABLE_LIGHT_SOURCE"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "CYLINDER"
      role: "HANDLE"
      detail: "LOD0"
    - type: "CONE"
      role: "FLAME"
      detail: "LOD0"
    - type: "TORUS"
      role: "COLLAR"
      detail: "LOD0"
    - type: "BOX"
      role: "BRACKET"
      detail: "LOD0"
  triangle_budget: 1600
  vertex_budget: 1040
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CHARRED_WOOD"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#3E2C1E"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "IRON_COLLAR"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#5C6064"
      metallic: 0.8
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "FLAME_GRADIENT"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#F28A2E"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.14
    y: 0.95
    z: 0.14
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.15:1.00:0.15"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "IGNITE_ONCE"
      frame_start: 0
      frame_end: 24
      fps: 30
      loop: false
    - name: "BURN_LOOP"
      frame_start: 25
      frame_end: 84
      fps: 30
      loop: true
  state_machine: "IGNITE_ONCE_TO_BURN_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_LIGHT"
      trigger: "KEY_E"
      response: "PLAY_IGNITE_ONCE"
    - event: "ON_SUSTAIN"
      trigger: "DURATION_GT_1S"
      response: "PLAY_BURN_LOOP"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2000
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M015_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_torch/DESIGN.md"
  design_dir: "hand_painted_fantasy_torch"
  model_asset: "assets/M015_torch.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---
