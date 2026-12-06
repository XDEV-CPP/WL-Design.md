---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M033"
  slug: "arch_bridge"
  name_zh: "拱桥"
  name_en: "Arch Bridge"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "CROSSING_BRIDGE_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "ARCH"
      role: "DECK"
      detail: "LOD0"
    - type: "BOX"
      role: "PARAPET"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "PIER"
      detail: "LOD0"
    - type: "PLANE"
      role: "ROADBED"
      detail: "LOD0"
  triangle_budget: 9800
  vertex_budget: 6370
  lod_levels: 3
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "CUT_STONE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A8A49A"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "MORTAR_JOINT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#7C786E"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "ASPHALT"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#33363A"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 14
    y: 4.5
    z: 3.2
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.32:0.23"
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
    - event: "ON_LOAD"
      trigger: "MASS_GT_1000KG"
      response: "PLAY_STATIC"
  physics: "MESH_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "OBJ"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 12250
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M033_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_arch_bridge/DESIGN.md"
  design_dir: "modular_pbr_arch_bridge"
  model_asset: "assets/M033_arch_bridge.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M033 拱桥（Arch Bridge），类别 ARCHITECTURE，用途 CROSSING_BRIDGE_MODULE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，9800 三角面，6370 顶点，3 级 LOD
- 材质：3 槽，主色 #A8A49A，贴图 2048×2048
- 尺寸：14 × 4.5 × 3.2 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `arch_bridge`
- 限制：≤12250 三角面，≤2048 贴图，≤3 材质槽
