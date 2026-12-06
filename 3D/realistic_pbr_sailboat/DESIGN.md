---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M049"
  slug: "sailboat"
  name_zh: "帆船"
  name_en: "Sailboat"
  style: "REALISTIC_PBR"
  style_slug: "realistic_pbr"
  category_code: "C05"
  category: "VEHICLE"
purpose:
  primary_use: "MARINE_SIMULATION_SAILBOAT"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "SPINDLE"
      role: "HULL"
      detail: "LOD0"
    - type: "PLANE"
      role: "MAINSAIL"
      detail: "LOD0"
    - type: "PLANE"
      role: "JIB"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "MAST"
      detail: "LOD0"
    - type: "BOX"
      role: "KEEL"
      detail: "LOD0"
  triangle_budget: 14000
  vertex_budget: 9100
  lod_levels: 3
  origin: "GROUND_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 4
  slots:
    - id: "MAT_01"
      name: "GELCOAT_WHITE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#EDEBE6"
      metallic: 0.1
      roughness: 0.35
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "SAIL_CLOTH"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#F0EFE8"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "TEAK_DECK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A67A4A"
      metallic: 0
      roughness: 0.75
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_04"
      name: "STAINLESS_RIGGING"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B8BCC0"
      metallic: 0.9
      roughness: 0.25
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 3.2
    y: 12.5
    z: 9.8
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.26:1.00:0.78"
  pivot: "GROUND_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "VESSEL_5_NODE"
  clip_count: 3
  clips:
    - name: "SAIL_TRIM"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: false
    - name: "TACK_ONCE"
      frame_start: 91
      frame_end: 130
      fps: 30
      loop: false
    - name: "HEEL_LOOP"
      frame_start: 131
      frame_end: 180
      fps: 30
      loop: true
  state_machine: "SAIL_TRIM_TO_TACK_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_SAIL_TRIM"
    - event: "ON_TACK"
      trigger: "KEY_SPACE"
      response: "PLAY_TACK_ONCE"
    - event: "ON_HEEL"
      trigger: "WIND_GT_10MS"
      response: "PLAY_HEEL_LOOP"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 17500
  max_texture_size: 2048
  max_material_slots: 4
  max_node_count: 10
  naming_rule: "M049_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/realistic_pbr_sailboat/DESIGN.md"
  design_dir: "realistic_pbr_sailboat"
  model_asset: "assets/M049_sailboat.glb"
  manifest: "manifest.yaml"
  category_code: "C05"
---

## 速读

- 资产：M049 帆船（Sailboat），类别 VEHICLE，用途 MARINE_SIMULATION_SAILBOAT，风格 REALISTIC_PBR
- 几何：TRIANGULATED_ORGANIC，14000 三角面，9100 顶点，3 级 LOD
- 材质：4 槽，主色 #EDEBE6，贴图 2048×2048
- 尺寸：3.2 × 12.5 × 9.8 m
- 动画：3 段（SAIL_TRIM 0-90 帧 @30fps；TACK_ONCE 91-130 帧 @30fps；HEEL_LOOP 131-180 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `sailboat`
- 限制：≤17500 三角面，≤2048 贴图，≤4 材质槽
