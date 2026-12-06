---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M036"
  slug: "colonnade"
  name_zh: "廊柱"
  name_en: "Colonnade"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "CLASSICAL_COLONNADE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "CYLINDER"
      role: "COLUMN"
      detail: "LOD0"
    - type: "BOX"
      role: "CAPITAL"
      detail: "LOD0"
    - type: "BOX"
      role: "BASE"
      detail: "LOD0"
    - type: "PLANE"
      role: "FLUTE"
      detail: "LOD0"
  triangle_budget: 6800
  vertex_budget: 4420
  lod_levels: 3
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "MARBLE_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E4E1D8"
      metallic: 0
      roughness: 0.55
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "MARBLE_VEIN"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B9B4A8"
      metallic: 0
      roughness: 0.6
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "BRONZE_BAND"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9A7A3E"
      metallic: 0.8
      roughness: 0.4
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 6
    y: 5.5
    z: 1.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.92:0.20"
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
  physics: "MESH_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "OBJ"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 8500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M036_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_colonnade/DESIGN.md"
  design_dir: "modular_pbr_colonnade"
  model_asset: "assets/M036_colonnade.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M036 廊柱（Colonnade），类别 ARCHITECTURE，用途 CLASSICAL_COLONNADE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，6800 三角面，4420 顶点，3 级 LOD
- 材质：3 槽，主色 #E4E1D8，贴图 2048×2048
- 尺寸：6 × 5.5 × 1.2 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `colonnade`
- 限制：≤8500 三角面，≤2048 贴图，≤3 材质槽
