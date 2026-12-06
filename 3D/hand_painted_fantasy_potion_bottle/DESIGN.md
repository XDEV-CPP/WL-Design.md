---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M014"
  slug: "potion_bottle"
  name_zh: "药水玻璃瓶"
  name_en: "Potion Bottle"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "CONSUMABLE_ITEM"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "BODY"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "NECK"
      detail: "LOD0"
    - type: "SPHERE"
      role: "CORK"
      detail: "LOD0"
    - type: "PLANE"
      role: "LABEL"
      detail: "LOD0"
  triangle_budget: 1400
  vertex_budget: 910
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "GLASS_TINT"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#6FB6A8"
      metallic: 0.05
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "LIQUID_EMISSIVE"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#3FD2A0"
      metallic: 0
      roughness: 0.25
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "CORK_WOOD"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#A98454"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.12
    y: 0.24
    z: 0.12
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.50:1.00:0.50"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "SHAKE_ONCE"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "GLOW_LOOP"
      frame_start: 31
      frame_end: 90
      fps: 30
      loop: true
  state_machine: "SHAKE_ONCE_TO_GLOW_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_USE"
      trigger: "KEY_E"
      response: "PLAY_SHAKE_ONCE"
    - event: "ON_SELECT"
      trigger: "POINTER_HOVER"
      response: "PLAY_GLOW_LOOP"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 1750
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M014_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_potion_bottle/DESIGN.md"
  design_dir: "hand_painted_fantasy_potion_bottle"
  model_asset: "assets/M014_potion_bottle.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M014 药水玻璃瓶（Potion Bottle），类别 PROPS，用途 CONSUMABLE_ITEM，风格 HAND_PAINTED_FANTASY
- 几何：MANIFOLD_HARD_SURFACE，1400 三角面，910 顶点，2 级 LOD
- 材质：3 槽，主色 #6FB6A8，贴图 1024×1024
- 尺寸：0.12 × 0.24 × 0.12 m
- 动画：2 段（SHAKE_ONCE 0-30 帧 @30fps；GLOW_LOOP 31-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `potion_bottle`
- 限制：≤1750 三角面，≤1024 贴图，≤3 材质槽
