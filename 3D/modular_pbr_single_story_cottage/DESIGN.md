---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M031"
  slug: "single_story_cottage"
  name_zh: "单层小屋"
  name_en: "Single Story Cottage"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "RESIDENTIAL_COTTAGE_MODULE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "BOX"
      role: "WALL_MODULE"
      detail: "LOD0"
    - type: "PRISM"
      role: "GABLE_ROOF"
      detail: "LOD0"
    - type: "PLANE"
      role: "DOOR_OPENING"
      detail: "LOD0"
    - type: "BOX"
      role: "CHIMNEY"
      detail: "LOD0"
  triangle_budget: 14000
  vertex_budget: 9100
  lod_levels: 3
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "LIME_PLASTER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#DCD3BF"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "CLAY_TILE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A4B34"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "TIMBER_BEAM"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#5A3D26"
      metallic: 0
      roughness: 0.82
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 8
    y: 5
    z: 7
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.63:0.88"
  pivot: "MODULE_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 1
  clips:
    - name: "DOOR_OPEN"
      frame_start: 0
      frame_end: 40
      fps: 30
      loop: false
  state_machine: "DOOR_OPEN_SINGLE_STATE"
  interaction_events:
    - event: "ON_ENTER"
      trigger: "COLLISION_ENTER"
      response: "PLAY_DOOR_OPEN"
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
  max_triangles: 17500
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M031_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_single_story_cottage/DESIGN.md"
  design_dir: "modular_pbr_single_story_cottage"
  model_asset: "assets/M031_single_story_cottage.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M031 单层小屋（Single Story Cottage），类别 ARCHITECTURE，用途 RESIDENTIAL_COTTAGE_MODULE，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，14000 三角面，9100 顶点，3 级 LOD
- 材质：3 槽，主色 #DCD3BF，贴图 2048×2048
- 尺寸：8 × 5 × 7 m
- 动画：1 段（DOOR_OPEN 0-40 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `single_story_cottage`
- 限制：≤17500 三角面，≤2048 贴图，≤3 材质槽
