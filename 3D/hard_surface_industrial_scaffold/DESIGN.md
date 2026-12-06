---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M068"
  slug: "scaffold"
  name_zh: "脚手架"
  name_en: "Scaffold"
  style: "HARD_SURFACE_INDUSTRIAL"
  style_slug: "hard_surface_industrial"
  category_code: "C07"
  category: "INDUSTRIAL"
purpose:
  primary_use: "CONSTRUCTION_SCAFFOLD_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "TUBULAR_FRAME"
  primitives:
    - type: "CYLINDER"
      role: "STANDARD"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "LEDGER"
      detail: "LOD0"
    - type: "PLANE"
      role: "PLANK"
      detail: "LOD0"
    - type: "BOX"
      role: "COUPLER"
      detail: "LOD0"
  triangle_budget: 5200
  vertex_budget: 3380
  lod_levels: 3
  origin: "MOUNT_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "GALVANIZED_TUBE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9AA0A4"
      metallic: 0.85
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "TIMBER_PLANK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A98454"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "STEEL_COUPLER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6A6E72"
      metallic: 0.8
      roughness: 0.45
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 2.5
    y: 3
    z: 1.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.83:1.00:0.40"
  pivot: "MOUNT_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "STATIC"
      frame_start: 0
      frame_end: 1
      fps: 30
      loop: false
  state_machine: "STATIC_SINGLE_STATE"
  interaction_events:
    - event: "ON_ASSEMBLE"
      trigger: "GRID_ALIGN"
      response: "PLAY_STATIC"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 6500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M068_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/hard_surface_industrial_scaffold/DESIGN.md"
  design_dir: "hard_surface_industrial_scaffold"
  model_asset: "assets/M068_scaffold.glb"
  manifest: "manifest.yaml"
  category_code: "C07"
---

## 速读

- 资产：M068 脚手架（Scaffold），类别 INDUSTRIAL，用途 CONSTRUCTION_SCAFFOLD_MODULE，风格 HARD_SURFACE_INDUSTRIAL
- 几何：TUBULAR_FRAME，5200 三角面，3380 顶点，3 级 LOD
- 材质：3 槽，主色 #9AA0A4，贴图 2048×2048
- 尺寸：2.5 × 3 × 1.2 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `scaffold`
- 限制：≤6500 三角面，≤2048 贴图，≤3 材质槽
