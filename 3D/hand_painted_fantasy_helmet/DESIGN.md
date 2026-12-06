---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M019"
  slug: "helmet"
  name_zh: "头盔"
  name_en: "Helmet"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "HEAD_ARMOR"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "QUAD_DOMINANT_MANIFOLD"
  primitives:
    - type: "SPHERE"
      role: "SHELL"
      detail: "LOD0"
    - type: "PLANE"
      role: "VISOR"
      detail: "LOD0"
    - type: "PLANE"
      role: "CHEEK_GUARD"
      detail: "LOD0"
    - type: "CONE"
      role: "CREST"
      detail: "LOD0"
  triangle_budget: 2900
  vertex_budget: 1885
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "POLISHED_STEEL"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#B4BAC0"
      metallic: 0.85
      roughness: 0.28
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "LEATHER_LINER"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#4A3424"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "PLUME_RED"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#A83232"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.28
    y: 0.32
    z: 0.3
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.88:1.00:0.94"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "EQUIP_ONCE"
      frame_start: 0
      frame_end: 24
      fps: 30
      loop: false
  state_machine: "EQUIP_ONCE_SINGLE_STATE"
  interaction_events:
    - event: "ON_EQUIP"
      trigger: "KEY_E"
      response: "PLAY_EQUIP_ONCE"
  physics: "SPHERE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3625
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M019_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_helmet/DESIGN.md"
  design_dir: "hand_painted_fantasy_helmet"
  model_asset: "assets/M019_helmet.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M019 头盔（Helmet），类别 PROPS，用途 HEAD_ARMOR，风格 HAND_PAINTED_FANTASY
- 几何：QUAD_DOMINANT_MANIFOLD，2900 三角面，1885 顶点，2 级 LOD
- 材质：3 槽，主色 #B4BAC0，贴图 1024×1024
- 尺寸：0.28 × 0.32 × 0.3 m
- 动画：1 段（EQUIP_ONCE 0-24 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `helmet`
- 限制：≤3625 三角面，≤1024 贴图，≤3 材质槽
