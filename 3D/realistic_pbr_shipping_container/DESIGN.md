---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M050"
  slug: "shipping_container"
  name_zh: "货运集装箱"
  name_en: "Shipping Container"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "LOGISTICS_STATIC_CONTAINER"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CORRUGATED_WALL"
      detail: "LOD0"
    - type: "BOX"
      role: "END_DOOR"
      detail: "LOD0"
    - type: "BOX"
      role: "CORNER_CASTING"
      detail: "LOD0"
    - type: "BOX"
      role: "ROOF_PANEL"
      detail: "LOD0"
  triangle_budget: 3800
  vertex_budget: 2470
  lod_levels: 2
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "CORTEN_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A4B34"
      metallic: 0.7
      roughness: 0.55
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "PAINT_BLUE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2C4A7A"
      metallic: 0.3
      roughness: 0.5
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "DOOR_GASKET"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#22262A"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "MARKING_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E8E8E4"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 2.44
    y: 2.59
    z: 6.06
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.40:0.43:1.00"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "DOOR_OPEN"
      frame_start: 0
      frame_end: 36
      fps: 30
      loop: false
  state_machine: "DOOR_OPEN_SINGLE_STATE"
  interaction_events:
    - event: "ON_UNLOAD"
      trigger: "KEY_E"
      response: "PLAY_DOOR_OPEN"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4750
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 8
  naming_rule: "M050_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_shipping_container/DESIGN.md"
  design_dir: "realistic_pbr_shipping_container"
  model_asset: "assets/M050_shipping_container.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M050 货运集装箱（Shipping Container），类别 VEHICLE，用途 LOGISTICS_STATIC_CONTAINER，风格 REALISTIC_PBR
- 几何：MANIFOLD_HARD_SURFACE，3800 三角面，2470 顶点，2 级 LOD
- 材质：4 槽，主色 #8A4B34，贴图 2048×2048
- 尺寸：2.44 × 2.59 × 6.06 m
- 动画：1 段（DOOR_OPEN 0-36 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `shipping_container`
- 限制：≤4750 三角面，≤2048 贴图，≤4 材质槽
