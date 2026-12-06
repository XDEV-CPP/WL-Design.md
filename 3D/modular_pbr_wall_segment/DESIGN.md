---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M037"
  slug: "wall_segment"
  name_zh: "围墙段"
  name_en: "Wall Segment"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "PERIMETER_WALL_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "BOX"
      role: "WALL_PANEL"
      detail: "LOD0"
    - type: "BOX"
      role: "COPING"
      detail: "LOD0"
    - type: "BOX"
      role: "PILASTER"
      detail: "LOD0"
    - type: "PLANE"
      role: "TEXTURE_SEAM"
      detail: "LOD0"
  triangle_budget: 2400
  vertex_budget: 1560
  lod_levels: 2
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BRICK_RED"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9A5238"
      metallic: 0
      roughness: 0.88
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "MORTAR"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B9B2A2"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "STONE_COPING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9C988E"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 4
    y: 2.5
    z: 0.35
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.63:0.09"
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
    - event: "ON_STREAM_IN"
      trigger: "DISTANCE_LT_20M"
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
  max_triangles: 3000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M037_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_wall_segment/DESIGN.md"
  design_dir: "modular_pbr_wall_segment"
  model_asset: "assets/M037_wall_segment.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M037 围墙段（Wall Segment），类别 ARCHITECTURE，用途 PERIMETER_WALL_MODULE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，2400 三角面，1560 顶点，2 级 LOD
- 材质：3 槽，主色 #9A5238，贴图 2048×2048
- 尺寸：4 × 2.5 × 0.35 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `wall_segment`
- 限制：≤3000 三角面，≤2048 贴图，≤3 材质槽
