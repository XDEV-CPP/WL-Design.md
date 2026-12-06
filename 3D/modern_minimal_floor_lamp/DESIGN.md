---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M026"
  slug: "floor_lamp"
  name_zh: "落地灯"
  name_en: "Floor Lamp"
  style: "MODERN_MINIMAL"
  style_slug: "modern_minimal"
  category_code: "C03"
  category: "FURNITURE"
purpose:
  primary_use: "AMBIENT_FLOOR_LIGHTING"
  scene_type: "REALTIME_3D"
  target_platform: "PC_CONSOLE"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P2"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "CYLINDER"
      role: "BASE"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "STEM"
      detail: "LOD0"
    - type: "CONE"
      role: "SHADE"
      detail: "LOD0"
    - type: "SPHERE"
      role: "BULB"
      detail: "LOD0"
  triangle_budget: 1900
  vertex_budget: 1235
  lod_levels: 2
  origin: "FLOOR_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "BRUSHED_BRASS"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#B99A55"
      metallic: 0.8
      roughness: 0.32
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_02"
      name: "FABRIC_SHADE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#E8DFC9"
      metallic: 0
      roughness: 0.9
      texture_set: "BASE_COLOR_NORMAL_ORM"
    - id: "MAT_03"
      name: "EMISSIVE_BULB"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#FFE3A8"
      metallic: 0
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM"
  texture_resolution: "1024x1024"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM"
dimensions:
  bounding_box:
    x: 0.38
    y: 1.65
    z: 0.38
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "0.23:1.00:0.23"
  pivot: "FLOOR_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "NODE_STATIC_1"
  clip_count: 2
  clips:
    - name: "SWITCH_ON"
      frame_start: 0
      frame_end: 20
      fps: 30
      loop: false
    - name: "DIM_LOOP"
      frame_start: 21
      frame_end: 60
      fps: 30
      loop: true
  state_machine: "SWITCH_ON_TO_DIM_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_TOGGLE"
      trigger: "POINTER_DOWN"
      response: "PLAY_SWITCH_ON"
    - event: "ON_DIM"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_DIM_LOOP"
  physics: "CYLINDER_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 2375
  max_texture_size: 1024
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M026_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/modern_minimal_floor_lamp/DESIGN.md"
  design_dir: "modern_minimal_floor_lamp"
  model_asset: "assets/M026_floor_lamp.glb"
  manifest: "manifest.yaml"
  category_code: "C03"
---

## 速读

- 资产：M026 落地灯（Floor Lamp），类别 FURNITURE，用途 AMBIENT_FLOOR_LIGHTING，风格 MODERN_MINIMAL
- 几何：MANIFOLD_HARD_SURFACE，1900 三角面，1235 顶点，2 级 LOD
- 材质：3 槽，主色 #B99A55，贴图 1024×1024
- 尺寸：0.38 × 1.65 × 0.38 m
- 动画：2 段（SWITCH_ON 0-20 帧 @30fps；DIM_LOOP 21-60 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `floor_lamp`
- 限制：≤2375 三角面，≤1024 贴图，≤3 材质槽
