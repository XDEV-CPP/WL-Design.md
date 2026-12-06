---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M038"
  slug: "roof_tile_module"
  name_zh: "屋顶瓦片模块"
  name_en: "Roof Tile Module"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "ROOF_TILING_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "PLANE"
      role: "TILE_GRID"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "RIDGE"
      detail: "LOD0"
    - type: "BOX"
      role: "OVERLAP_LIP"
      detail: "LOD0"
    - type: "PLANE"
      role: "UNDERLAY"
      detail: "LOD0"
  triangle_budget: 1800
  vertex_budget: 1170
  lod_levels: 2
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CERAMIC_TILE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A4B34"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "MOSS_PATINA"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A6B3A"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BITUMEN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A2C2E"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 1
    y: 0.12
    z: 1
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.12:1.00"
  pivot: "MODULE_ORIGIN"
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
    - event: "ON_SNAP"
      trigger: "GRID_ALIGN"
      response: "PLAY_STATIC"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "OBJ"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M038_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_roof_tile_module/DESIGN.md"
  design_dir: "modular_pbr_roof_tile_module"
  model_asset: "assets/M038_roof_tile_module.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M038 屋顶瓦片模块（Roof Tile Module），类别 ARCHITECTURE，用途 ROOF_TILING_MODULE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，1800 三角面，1170 顶点，2 级 LOD
- 材质：3 槽，主色 #8A4B34，贴图 2048×2048
- 尺寸：1 × 0.12 × 1 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `roof_tile_module`
- 限制：≤2250 三角面，≤2048 贴图，≤3 材质槽
