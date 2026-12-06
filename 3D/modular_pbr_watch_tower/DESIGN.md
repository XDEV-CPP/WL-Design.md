---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M034"
  slug: "watch_tower"
  name_zh: "塔楼"
  name_en: "Watch Tower"
  style: "MODULAR_PBR"
  style_slug: "modular_pbr"
  category_code: "C04"
  category: "ARCHITECTURE"
purpose:
  primary_use: "FORTIFICATION_TOWER"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_GRID_ALIGNED"
  primitives:
    - type: "CYLINDER"
      role: "SHAFT"
      detail: "LOD0"
    - type: "CONE"
      role: "ROOF_SPIRE"
      detail: "LOD0"
    - type: "PLANE"
      role: "ARROW_SLIT"
      detail: "LOD0"
    - type: "BOX"
      role: "BATTLEMENT"
      detail: "LOD0"
  triangle_budget: 16000
  vertex_budget: 10400
  lod_levels: 4
  origin: "MODULE_ORIGIN"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "GRANITE_BLOCK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8E8B84"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "SLATE_ROOF"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3E454C"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "OAK_DOOR"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B4A2F"
      metallic: 0
      roughness: 0.82
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_GRID_ALIGNED"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 5
    y: 14
    z: 5
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.36:1.00:0.36"
  pivot: "MODULE_ORIGIN"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "GATE_LIFT"
      frame_start: 0
      frame_end: 50
      fps: 30
      loop: false
    - name: "BELL_RING"
      frame_start: 51
      frame_end: 90
      fps: 30
      loop: false
  state_machine: "GATE_LIFT_TO_BELL_RING_BLEND_0P2S"
  interaction_events:
    - event: "ON_GATE"
      trigger: "COLLISION_ENTER"
      response: "PLAY_GATE_LIFT"
    - event: "ON_ALERT"
      trigger: "KEY_SPACE"
      response: "PLAY_BELL_RING"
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
  max_triangles: 20000
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M034_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modular_pbr_watch_tower/DESIGN.md"
  design_dir: "modular_pbr_watch_tower"
  model_asset: "assets/M034_watch_tower.glb"
  manifest: "manifest.yaml"
  category_code: "C04"
---

## 速读

- 资产：M034 塔楼（Watch Tower），类别 ARCHITECTURE，用途 FORTIFICATION_TOWER，风格 MODULAR_PBR
- 几何：MANIFOLD_GRID_ALIGNED，16000 三角面，10400 顶点，4 级 LOD
- 材质：3 槽，主色 #8E8B84，贴图 2048×2048
- 尺寸：5 × 14 × 5 m
- 动画：2 段（GATE_LIFT 0-50 帧 @30fps；BELL_RING 51-90 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `watch_tower`
- 限制：≤20000 三角面，≤2048 贴图，≤3 材质槽
