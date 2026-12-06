---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M028"
  slug: "storage_cabinet"
  name_zh: "储物柜"
  name_en: "Storage Cabinet"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "ENCLOSED_STORAGE"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "BOX"
      role: "CARCASS"
      detail: "LOD0"
    - type: "PLANE"
      role: "DOOR"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "HANDLE"
      detail: "LOD0"
    - type: "BOX"
      role: "SHELF"
      detail: "LOD0"
  triangle_budget: 3900
  vertex_budget: 2535
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "LAMINATE_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#EDEBE6"
      metallic: 0
      roughness: 0.7
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "EDGE_BANDING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B9B4AA"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "STEEL_HANDLE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#8A8E92"
      metallic: 0.85
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.9
    y: 1.8
    z: 0.45
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.50:1.00:0.25"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "DOOR_OPEN"
      frame_start: 0
      frame_end: 32
      fps: 30
      loop: false
    - name: "DOOR_CLOSE"
      frame_start: 33
      frame_end: 62
      fps: 30
      loop: false
  state_machine: "DOOR_OPEN_TO_DOOR_CLOSE_BLEND_0P2S"
  interaction_events:
    - event: "ON_OPEN"
      trigger: "POINTER_DOWN"
      response: "PLAY_DOOR_OPEN"
    - event: "ON_CLOSE"
      trigger: "COLLISION_EXIT"
      response: "PLAY_DOOR_CLOSE"
  physics: "BOX_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4875
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M028_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_storage_cabinet/DESIGN.md"
  design_dir: "modern_minimal_storage_cabinet"
  model_asset: "assets/M028_storage_cabinet.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M028 储物柜（Storage Cabinet），类别 FURNITURE，用途 ENCLOSED_STORAGE，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，3900 三角面，2535 顶点，2 级 LOD
- 材质：3 槽，主色 #EDEBE6，贴图 1024×1024
- 尺寸：0.9 × 1.8 × 0.45 m
- 动画：2 段（DOOR_OPEN 0-32 帧 @30fps；DOOR_CLOSE 33-62 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `storage_cabinet`
- 限制：≤4875 三角面，≤1024 贴图，≤3 材质槽
