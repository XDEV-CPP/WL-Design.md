---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M087"
  slug: "location_pin"
  name_zh: "定位标记"
  name_en: "Location Pin"
  style: "FLAT_UNLIT_UI"
  style_slug: "flat_unlit_ui"
  category_code: "C09"
  category: "UI_ABSTRACT"
purpose:
  primary_use: "UI_MAP_MARKER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "UNLIT_EMISSIVE"
  priority: "P2"
geometry:
  topology: "CLEAN_MANIFOLD_LOW_POLY"
  primitives:
    - type: "CONE"
      role: "PIN_BODY"
      detail: "LOD0"
    - type: "SPHERE"
      role: "PIN_HEAD"
      detail: "LOD0"
    - type: "PLANE"
      role: "GROUND_RING"
      detail: "LOD0"
  triangle_budget: 380
  vertex_budget: 247
  lod_levels: 1
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "UNLIT_ALERT"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#E0483A"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
    - id: "MAT_02"
      name: "EMISSIVE_GLOW"
      workflow: "UNLIT_EMISSIVE"
      base_color: "#FFAE9E"
      metallic: 0
      roughness: 0
      texture_set: "BASE_COLOR_EMISSIVE"
  texture_resolution: "512x512"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.1
    y: 0.16
    z: 0.03
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.63:1.00:0.19"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "UI_1_NODE"
  clip_count: 2
  clips:
    - name: "DROP_ONCE"
      frame_start: 0
      frame_end: 30
      fps: 60
      loop: false
    - name: "BOUNCE_LOOP"
      frame_start: 31
      frame_end: 90
      fps: 60
      loop: true
  state_machine: "DROP_ONCE_TO_BOUNCE_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_PLACE"
      trigger: "POINTER_DOWN"
      response: "PLAY_DROP_ONCE"
    - event: "ON_FOCUS"
      trigger: "POINTER_HOVER"
      response: "PLAY_BOUNCE_LOOP"
  physics: "NO_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 475
  max_texture_size: 512
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M087_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/flat_unlit_ui_location_pin/DESIGN.md"
  design_dir: "flat_unlit_ui_location_pin"
  model_asset: "assets/M087_location_pin.glb"
  manifest: "manifest.yaml"
  category_code: "C09"
---
