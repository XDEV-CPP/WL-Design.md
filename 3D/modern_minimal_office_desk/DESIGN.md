---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M022"
  slug: "office_desk"
  name_zh: "办公桌"
  name_en: "Office Desk"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "WORKSTATION_DESK"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "TOP"
      detail: "LOD0"
    - type: "BOX"
      role: "LEG"
      detail: "LOD0"
    - type: "BOX"
      role: "DRAWER"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "CABLE_GROMMET"
      detail: "LOD0"
  triangle_budget: 3400
  vertex_budget: 2210
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "ASH_VENEER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C9A97A"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "POWDER_STEEL"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#4A4E52"
      metallic: 0.7
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1.6
    y: 0.75
    z: 0.8
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.47:0.50"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "DRAWER_OPEN"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "DRAWER_CLOSE"
      frame_start: 31
      frame_end: 58
      fps: 30
      loop: false
  state_machine: "DRAWER_OPEN_TO_DRAWER_CLOSE_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "POINTER_DOWN"
      response: "PLAY_DRAWER_OPEN"
    - event: "ON_CLOSE"
      trigger: "POINTER_UP"
      response: "PLAY_DRAWER_CLOSE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4250
  max_texture_size: 1024
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M022_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_office_desk/DESIGN.md"
  design_dir: "modern_minimal_office_desk"
  model_asset: "assets/M022_office_desk.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M022 办公桌（Office Desk），类别 FURNITURE，用途 WORKSTATION_DESK，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，3400 三角面，2210 顶点，2 级 LOD
- 材质：2 槽，主色 #C9A97A，贴图 1024×1024
- 尺寸：1.6 × 0.75 × 0.8 m
- 动画：2 段（DRAWER_OPEN 0-30 帧 @30fps；DRAWER_CLOSE 31-58 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `office_desk`
- 限制：≤4250 三角面，≤1024 贴图，≤2 材质槽
