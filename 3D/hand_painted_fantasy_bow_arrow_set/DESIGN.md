---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M020"
  slug: "bow_arrow_set"
  name_zh: "弓箭组"
  name_en: "Bow And Arrow Set"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "RANGED_WEAPON_SET"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "CURVED_PLANE"
      role: "LIMB"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STRING"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "ARROW_SHAFT"
      detail: "LOD0"
    - type: "CONE"
      role: "ARROWHEAD"
      detail: "LOD0"
  triangle_budget: 2400
  vertex_budget: 1560
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "YEW_WOOD"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#7A4B2A"
      metallic: 0
      roughness: 0.78
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "LINEN_STRING"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#D8CCAA"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "IRON_TIP"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#8A8E92"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.1
    y: 1.4
    z: 0.12
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.07:1.00:0.09"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "DRAW_ONCE"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "RELEASE_ONCE"
      frame_start: 31
      frame_end: 48
      fps: 30
      loop: false
  state_machine: "DRAW_ONCE_TO_RELEASE_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_AIM"
      trigger: "POINTER_DOWN"
      response: "PLAY_DRAW_ONCE"
    - event: "ON_SHOOT"
      trigger: "POINTER_UP"
      response: "PLAY_RELEASE_ONCE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 3000
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M020_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_bow_arrow_set/DESIGN.md"
  design_dir: "hand_painted_fantasy_bow_arrow_set"
  model_asset: "assets/M020_bow_arrow_set.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M020 弓箭组（Bow And Arrow Set），类别 PROPS，用途 RANGED_WEAPON_SET，风格 HAND_PAINTED_FANTASY
- 几何：TRIANGULATED_ORGANIC，2400 三角面，1560 顶点，2 级 LOD
- 材质：3 槽，主色 #7A4B2A，贴图 1024×1024
- 尺寸：0.1 × 1.4 × 0.12 m
- 动画：2 段（DRAW_ONCE 0-30 帧 @30fps；RELEASE_ONCE 31-48 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `bow_arrow_set`
- 限制：≤3000 三角面，≤1024 贴图，≤3 材质槽
