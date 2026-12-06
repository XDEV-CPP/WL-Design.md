---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M017"
  slug: "key"
  name_zh: "钥匙"
  name_en: "Key"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "QUEST_KEY_ITEM"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "SHAFT"
      detail: "LOD0"
    - type: "TORUS"
      role: "BOW"
      detail: "LOD0"
    - type: "BOX"
      role: "TOOTH"
      detail: "LOD0"
  triangle_budget: 600
  vertex_budget: 390
  lod_levels: 1
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "WROUGHT_IRON"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#8A8E92"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "PATINA_VERDIGRIS"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#4E8C7A"
      metallic: 0.3
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.04
    y: 0.16
    z: 0.02
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.25:1.00:0.13"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "TURN_ONCE"
      frame_start: 0
      frame_end: 20
      fps: 30
      loop: false
  state_machine: "TURN_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_UNLOCK"
      trigger: "COLLISION_ENTER"
      response: "PLAY_TURN_ONCE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 750
  max_texture_size: 1024
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M017_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_key/DESIGN.md"
  design_dir: "hand_painted_fantasy_key"
  model_asset: "assets/M017_key.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M017 钥匙（Key），类别 PROPS，用途 QUEST_KEY_ITEM，风格 HAND_PAINTED_FANTASY
- 几何：MANIFOLD_HARD_SURFACE，600 三角面，390 顶点，1 级 LOD
- 材质：2 槽，主色 #8A8E92，贴图 1024×1024
- 尺寸：0.04 × 0.16 × 0.02 m
- 动画：1 段（TURN_ONCE 0-20 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `key`
- 限制：≤750 三角面，≤1024 贴图，≤2 材质槽
