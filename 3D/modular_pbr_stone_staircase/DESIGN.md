---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M035"
  slug: "stone_staircase"
  name_zh: "石阶楼梯"
  name_en: "Stone Staircase"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "VERTICAL_CIRCULATION_STAIR"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "BOX"
      role: "STEP"
      detail: "LOD0"
    - type: "BOX"
      role: "RISER"
      detail: "LOD0"
    - type: "PLANE"
      role: "LANDING"
      detail: "LOD0"
    - type: "BOX"
      role: "SIDE_STRINGER"
      detail: "LOD0"
  triangle_budget: 4200
  vertex_budget: 2730
  lod_levels: 3
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 2
  slots:
    - id: "MAT_01"
      name: "LIMESTONE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#C2BCAE"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "WEAR_EDGE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9A9488"
      metallic: 0
      roughness: 0.92
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 2.4
    y: 1.8
    z: 4
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.60:0.45:1.00"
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
    - event: "ON_STEP"
      trigger: "COLLISION_ENTER"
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
  max_triangles: 5250
  max_texture_size: 2048
  max_material_slots: 2
  max_node_count: 8
  naming_rule: "M035_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_stone_staircase/DESIGN.md"
  design_dir: "modular_pbr_stone_staircase"
  model_asset: "assets/M035_stone_staircase.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M035 石阶楼梯（Stone Staircase），类别 ARCHITECTURE，用途 VERTICAL_CIRCULATION_STAIR，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，4200 三角面，2730 顶点，3 级 LOD
- 材质：2 槽，主色 #C2BCAE，贴图 2048×2048
- 尺寸：2.4 × 1.8 × 4 m
- 动画：1 段（STATIC 0-1 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `stone_staircase`
- 限制：≤5250 三角面，≤2048 贴图，≤2 材质槽
