---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M032"
  slug: "modern_house"
  name_zh: "现代住宅"
  name_en: "Modern House"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "RESIDENTIAL_VILLA_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P0"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "BOX"
      role: "CONCRETE_SLAB"
      detail: "LOD0"
    - type: "PLANE"
      role: "GLAZING"
      detail: "LOD0"
    - type: "BOX"
      role: "CANTILEVER"
      detail: "LOD0"
    - type: "PLANE"
      role: "FLAT_ROOF"
      detail: "LOD0"
  triangle_budget: 22000
  vertex_budget: 14300
  lod_levels: 4
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CONCRETE_FAIR"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B8B6AE"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "GLASS_LOW_E"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A3A44"
      metallic: 0.1
      roughness: 0.12
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "ANODIZED_FRAME"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3C4044"
      metallic: 0.8
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 12
    y: 7.5
    z: 10
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.63:0.83"
  pivot: "MODULE_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "SLIDING_DOOR"
      frame_start: 0
      frame_end: 45
      fps: 30
      loop: false
  state_machine: "SLIDING_DOOR_SINGLE_STATE"
  interaction_events:
    - event: "ON_APPROACH"
      trigger: "DISTANCE_LT_3M"
      response: "PLAY_SLIDING_DOOR"
  physics: "MESH_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "USDZ_1_0"
    - "OBJ"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 27500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M032_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_modern_house/DESIGN.md"
  design_dir: "modular_pbr_modern_house"
  model_asset: "assets/M032_modern_house.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M032 现代住宅（Modern House），类别 ARCHITECTURE，用途 RESIDENTIAL_VILLA_MODULE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，22000 三角面，14300 顶点，4 级 LOD
- 材质：3 槽，主色 #B8B6AE，贴图 2048×2048
- 尺寸：12 × 7.5 × 10 m
- 动画：1 段（SLIDING_DOOR 0-45 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `modern_house`
- 限制：≤27500 三角面，≤2048 贴图，≤3 材质槽
