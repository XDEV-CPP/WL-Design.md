---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M018"
  slug: "scroll"
  name_zh: "卷轴"
  name_en: "Scroll"
  style: "HAND_PAINTED_FANTASY"
  style_slug: "hand_painted_fantasy"
  category_code: "C02"
  category: "PROPS"
purpose:
  primary_use: "READABLE_LORE_ITEM"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_HAND_PAINTED"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "PARCHMENT"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "ROD"
      detail: "LOD0"
    - type: "PLANE"
      role: "SEAL_RIBBON"
      detail: "LOD0"
  triangle_budget: 900
  vertex_budget: 585
  lod_levels: 1
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "PARCHMENT"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#E4D6B4"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_02"
      name: "WAX_SEAL"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#9B2D2D"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL"
    - id: "MAT_03"
      name: "WOOD_ROD"
      workflow: "PBR_HAND_PAINTED"
      base_color: "#6B4A2F"
      metallic: 0
      roughness: 0.85
      texture_set: "BASE_COLOR_NORMAL"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL"
dimensions:
  bounding_box:
    x: 0.3
    y: 0.1
    z: 0.1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.33:0.33"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "UNROLL_ONCE"
      frame_start: 0
      frame_end: 36
      fps: 30
      loop: false
    - name: "ROLL_ONCE"
      frame_start: 37
      frame_end: 70
      fps: 30
      loop: false
  state_machine: "UNROLL_ONCE_TO_ROLL_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_READ"
      trigger: "KEY_E"
      response: "PLAY_UNROLL_ONCE"
    - event: "ON_CLOSE"
      trigger: "POINTER_DOWN"
      response: "PLAY_ROLL_ONCE"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 1125
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M018_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hand_painted_fantasy_scroll/DESIGN.md"
  design_dir: "hand_painted_fantasy_scroll"
  model_asset: "assets/M018_scroll.glb"
  manifest: "manifest.yaml"
  category_code: "C02"
---

## 速读

- 资产：M018 卷轴（Scroll），类别 PROPS，用途 READABLE_LORE_ITEM，风格 HAND_PAINTED_FANTASY
- 几何：MANIFOLD_HARD_SURFACE，900 三角面，585 顶点，1 级 LOD
- 材质：3 槽，主色 #E4D6B4，贴图 1024×1024
- 尺寸：0.3 × 0.1 × 0.1 m
- 动画：2 段（UNROLL_ONCE 0-36 帧 @30fps；ROLL_ONCE 37-70 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `scroll`
- 限制：≤1125 三角面，≤1024 贴图，≤3 材质槽
