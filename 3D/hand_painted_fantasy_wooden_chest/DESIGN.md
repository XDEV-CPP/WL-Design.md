---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M013"
  slug: "wooden_chest"
  name_zh: "木质宝箱"
  name_en: "Wooden Chest"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "LOOT_CONTAINER"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "BODY"
      detail: "LOD0"
    - type: "BOX"
      role: "LID"
      detail: "LOD0"
    - type: "TORUS"
      role: "HINGE"
      detail: "LOD0"
    - type: "BOX"
      role: "LOCK_PLATE"
      detail: "LOD0"
  triangle_budget: 2600
  vertex_budget: 1690
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "AGED_OAK"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#6B482A"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "IRON_BAND"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#5A5E62"
      metallic: 0.75
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "GOLD_LOCK"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#C9A227"
      metallic: 0.8
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.9
    y: 0.6
    z: 0.6
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.67:0.67"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "OPEN_ONCE"
      frame_start: 0
      frame_end: 36
      fps: 30
      loop: false
    - name: "CLOSE_ONCE"
      frame_start: 37
      frame_end: 70
      fps: 30
      loop: false
  state_machine: "OPEN_ONCE_TO_CLOSE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_INTERACT"
      trigger: "KEY_E"
      response: "PLAY_OPEN_ONCE"
    - event: "ON_CLOSE"
      trigger: "COLLISION_EXIT"
      response: "PLAY_CLOSE_ONCE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3250
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M013_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_wooden_chest/DESIGN.md"
  design_dir: "hand_painted_fantasy_wooden_chest"
  model_asset: "assets/M013_wooden_chest.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M013 木质宝箱（Wooden Chest），类别 PROPS，用途 LOOT_CONTAINER，风格 HAND_PAINTED_FANTASY
- 几何：MANIFOLD_HARD_SURFACE，2600 三角面，1690 顶点，2 级 LOD
- 材质：3 槽，主色 #6B482A，贴图 1024×1024
- 尺寸：0.9 × 0.6 × 0.6 m
- 动画：2 段（OPEN_ONCE 0-36 帧 @30fps；CLOSE_ONCE 37-70 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `wooden_chest`
- 限制：≤3250 三角面，≤1024 贴图，≤3 材质槽
