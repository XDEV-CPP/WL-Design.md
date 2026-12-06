---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M016"
  slug: "backpack"
  name_zh: "背包"
  name_en: "Backpack"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "INVENTORY_CARRIER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "BOX"
      role: "MAIN_BAG"
      detail: "LOD0"
    - type: "PLANE"
      role: "FLAP"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STRAP"
      detail: "LOD0"
    - type: "BOX"
      role: "SIDE_POCKET"
      detail: "LOD0"
  triangle_budget: 3100
  vertex_budget: 2015
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CANVAS_OLIVE"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#5B6244"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "LEATHER_STRAP"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#6B4A2F"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "BRASS_BUCKLE"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#C09A3E"
      metallic: 0.8
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.42
    y: 0.55
    z: 0.24
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.76:1.00:0.44"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "UNBUCKLE_ONCE"
      frame_start: 0
      frame_end: 28
      fps: 30
      loop: false
    - name: "SWAY_LOOP"
      frame_start: 29
      frame_end: 80
      fps: 30
      loop: true
  state_machine: "UNBUCKLE_ONCE_TO_SWAY_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "KEY_E"
      response: "PLAY_UNBUCKLE_ONCE"
    - event: "ON_MOVE"
      trigger: "AXIS_VERTICAL"
      response: "PLAY_SWAY_LOOP"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3875
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M016_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_backpack/DESIGN.md"
  design_dir: "hand_painted_fantasy_backpack"
  model_asset: "assets/M016_backpack.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M016 背包（Backpack），类别 PROPS，用途 INVENTORY_CARRIER，风格 HAND_PAINTED_FANTASY
- 几何：QUAD_DOMINANT_MANIFOLD，3100 三角面，2015 顶点，2 级 LOD
- 材质：3 槽，主色 #5B6244，贴图 1024×1024
- 尺寸：0.42 × 0.55 × 0.24 m
- 动画：2 段（UNBUCKLE_ONCE 0-28 帧 @30fps；SWAY_LOOP 29-80 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `backpack`
- 限制：≤3875 三角面，≤1024 贴图，≤3 材质槽
