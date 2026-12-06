---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M011"
  slug: "long_sword"
  name_zh: "长剑"
  name_en: "Long Sword"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "MELEE_WEAPON_PROP"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "BLADE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "GRIP"
      detail: "LOD0"
    - type: "BOX"
      role: "CROSSGUARD"
      detail: "LOD0"
    - type: "SPHERE"
      role: "POMMEL"
      detail: "LOD0"
  triangle_budget: 1800
  vertex_budget: 1170
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "TEMPERED_STEEL"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#B9C0C7"
      metallic: 0.8
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "LEATHER_WRAP"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#5A3A24"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "BRASS_GUARD"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#C79A3C"
      metallic: 0.7
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.12
    y: 1.1
    z: 0.06
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.11:1.00:0.05"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "DRAW_ONCE"
      frame_start: 0
      frame_end: 24
      fps: 30
      loop: false
    - name: "SWING_01"
      frame_start: 25
      frame_end: 48
      fps: 30
      loop: false
  state_machine: "DRAW_ONCE_TO_SWING_01_BLEND_0P2S"
  interaction_events:
    - event: "ON_EQUIP"
      trigger: "KEY_E"
      response: "PLAY_DRAW_ONCE"
    - event: "ON_ATTACK"
      trigger: "POINTER_DOWN"
      response: "PLAY_SWING_01"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2250
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M011_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_long_sword/DESIGN.md"
  design_dir: "hand_painted_fantasy_long_sword"
  model_asset: "assets/M011_long_sword.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M011 长剑（Long Sword），类别 PROPS，用途 MELEE_WEAPON_PROP，风格 HAND_PAINTED_FANTASY
- 几何：MANIFOLD_HARD_SURFACE，1800 三角面，1170 顶点，2 级 LOD
- 材质：3 槽，主色 #B9C0C7，贴图 1024×1024
- 尺寸：0.12 × 1.1 × 0.06 m
- 动画：2 段（DRAW_ONCE 0-24 帧 @30fps；SWING_01 25-48 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `long_sword`
- 限制：≤2250 三角面，≤1024 贴图，≤3 材质槽
