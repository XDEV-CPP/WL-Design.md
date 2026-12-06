---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M060"
  slug: "dead_tree"
  name_zh: "枯木"
  name_en: "Dead Tree"
  style: "ORGANIC_REALISTIC"
  style_slug: "organic_realistic"
  category_code: "C06"
  category: "NATURE"
purpose:
  primary_use: "ENVIRONMENT_DEADWOOD"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_CONSOLE"
  render_pipeline: "PBR_ALPHA_TESTED"
  priority: "P2"
geometry:
  topology: "TRIANGULATED_ORGANIC"
  primitives:
    - type: "CYLINDER"
      role: "TRUNK"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "BARE_BRANCH"
      detail: "LOD0"
    - type: "CONE"
      role: "BROKEN_TOP"
      detail: "LOD0"
    - type: "POLYHEDRON"
      role: "ROOT_FLARE"
      detail: "LOD0"
  triangle_budget: 3400
  vertex_budget: 2210
  lod_levels: 2
  origin: "BASE_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "WEATHERED_BARK"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#6B6052"
      metallic: 0
      roughness: 0.94
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_02"
      name: "HEARTWOOD"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#9A8A72"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
    - id: "MAT_03"
      name: "FUNGUS_SHELF"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#A89070"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM_ALPHA"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_ATLAS_SHARED"
  texture_channels: "BASE_COLOR_NORMAL_ORM_ALPHA"
dimensions:
  bounding_box:
    x: 2.6
    y: 6.8
    z: 2.4
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.38:1.00:0.35"
  pivot: "BASE_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "CREAK_LOOP"
      frame_start: 0
      frame_end: 90
      fps: 30
      loop: true
    - name: "FALL_ONCE"
      frame_start: 91
      frame_end: 140
      fps: 30
      loop: false
  state_machine: "CREAK_LOOP_TO_FALL_ONCE_BLEND_0P2S"
  interaction_events:
    - event: "ON_WIND"
      trigger: "GLOBAL_WIND_PARAM"
      response: "PLAY_CREAK_LOOP"
    - event: "ON_DAMAGE"
      trigger: "HEALTH_LT_20"
      response: "PLAY_FALL_ONCE"
  physics: "CAPSULE_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 4250
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M060_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/organic_realistic_dead_tree/DESIGN.md"
  design_dir: "organic_realistic_dead_tree"
  model_asset: "assets/M060_dead_tree.glb"
  manifest: "manifest.yaml"
  category_code: "C06"
---

## 速读

- 资产：M060 枯木（Dead Tree），类别 NATURE，用途 ENVIRONMENT_DEADWOOD，风格 ORGANIC_REALISTIC
- 几何：TRIANGULATED_ORGANIC，3400 三角面，2210 顶点，2 级 LOD
- 材质：3 槽，主色 #6B6052，贴图 1024×1024
- 尺寸：2.6 × 6.8 × 2.4 m
- 动画：2 段（CREAK_LOOP 0-90 帧 @30fps；FALL_ONCE 91-140 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `dead_tree`
- 限制：≤4250 三角面，≤1024 贴图，≤3 材质槽
