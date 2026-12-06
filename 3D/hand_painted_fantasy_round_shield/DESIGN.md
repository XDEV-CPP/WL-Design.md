---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M012"
  slug: "round_shield"
  name_zh: "圆盾"
  name_en: "Round Shield"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "DEFENSIVE_EQUIPMENT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "DISC"
      detail: "LOD0"
    - type: "TORUS"
      role: "RIM"
      detail: "LOD0"
    - type: "SPHERE"
      role: "BOSS"
      detail: "LOD0"
    - type: "BOX"
      role: "STRAP"
      detail: "LOD0"
  triangle_budget: 2200
  vertex_budget: 1430
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "OAK_PLANK"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#7A5230"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "IRON_RIM"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#6E747A"
      metallic: 0.8
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "HERALD_PAINT"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#2C5A8C"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.62
    y: 0.62
    z: 0.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:1.00:0.16"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "RAISE_ONCE"
      frame_start: 0
      frame_end: 20
      fps: 30
      loop: false
    - name: "BASH_ONCE"
      frame_start: 21
      frame_end: 40
      fps: 30
      loop: false
  state_machine: "RAISE_ONCE_TO_BASH_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_EQUIP"
      trigger: "KEY_E"
      response: "PLAY_RAISE_ONCE"
    - event: "ON_BLOCK"
      trigger: "POINTER_DOWN"
      response: "PLAY_BASH_ONCE"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2750
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M012_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_round_shield/DESIGN.md"
  design_dir: "hand_painted_fantasy_round_shield"
  model_asset: "assets/M012_round_shield.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M012 圆盾（Round Shield），类别 PROPS，用途 DEFENSIVE_EQUIPMENT，风格 HAND_PAINTED_FANTASY
- 几何：MANIFOLD_HARD_SURFACE，2200 三角面，1430 顶点，2 级 LOD
- 材质：3 槽，主色 #7A5230，贴图 1024×1024
- 尺寸：0.62 × 0.62 × 0.1 m
- 动画：2 段（RAISE_ONCE 0-20 帧 @30fps；BASH_ONCE 21-40 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `round_shield`
- 限制：≤2750 三角面，≤1024 贴图，≤3 材质槽
