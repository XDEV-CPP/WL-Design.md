---
schema_version: "2.0.0"
template_id: "TPL-3D-ASSET-DESIGN-V1"
model:
  id: "M075"
  slug: "game_controller"
  name_zh: "游戏手柄"
  name_en: "Game Controller"
  style: "PRODUCT_STUDIO_CAD"
  style_slug: "product_studio_cad"
  category_code: "C08"
  category: "ELECTRONICS"
purpose:
  primary_use: "CONSUMER_GAMING_INPUT"
  scene_type: "REALTIME_3D"
  target_platform: "MOBILE_PC_WEB"
  render_pipeline: "PBR_METALLIC_ROUGHNESS"
  priority: "P1"
geometry:
  topology: "MANIFOLD_HARD_SURFACE"
  primitives:
    - type: "ROUNDED_BOX"
      role: "SHELL"
      detail: "LOD0"
    - type: "CYLINDER"
      role: "THUMBSTICK"
      detail: "LOD0"
    - type: "SPHERE"
      role: "TRIGGER"
      detail: "LOD0"
    - type: "BOX"
      role: "DPAD"
      detail: "LOD0"
  triangle_budget: 8600
  vertex_budget: 5590
  lod_levels: 3
  origin: "GEOMETRIC_CENTER"
  up_axis: "+Y"
  forward_axis: "+Z"
  unit: "METER"
materials:
  slot_count: 3
  slots:
    - id: "MAT_01"
      name: "SOFT_TOUCH_POLYMER"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#2A2E32"
      metallic: 0
      roughness: 0.8
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_02"
      name: "RUBBER_GRIP"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#1E2022"
      metallic: 0
      roughness: 0.95
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
    - id: "MAT_03"
      name: "LED_EMISSIVE"
      workflow: "PBR_METALLIC_ROUGHNESS"
      base_color: "#3FA9F5"
      metallic: 0
      roughness: 0.3
      texture_set: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
  texture_resolution: "2048x2048"
  uv_policy: "UV0_NON_OVERLAPPING"
  texture_channels: "BASE_COLOR_NORMAL_ORM_EMISSIVE"
dimensions:
  bounding_box:
    x: 0.16
    y: 0.1
    z: 0.06
  unit: "METER"
  real_world_scale: true
  aspect_ratio: "1.00:0.63:0.38"
  pivot: "GEOMETRIC_CENTER"
  scale_policy: "UNIFORM_1_0"
animation:
  rig: "PROP_2_NODE"
  clip_count: 2
  clips:
    - name: "STICK_TILT"
      frame_start: 0
      frame_end: 30
      fps: 30
      loop: false
    - name: "RUMBLE_LOOP"
      frame_start: 31
      frame_end: 80
      fps: 30
      loop: true
  state_machine: "STICK_TILT_TO_RUMBLE_LOOP_BLEND_0P2S"
  interaction_events:
    - event: "ON_MOVE"
      trigger: "AXIS_HORIZONTAL"
      response: "PLAY_STICK_TILT"
    - event: "ON_HAPTIC"
      trigger: "FORCE_FEEDBACK"
      response: "PLAY_RUMBLE_LOOP"
  physics: "CONVEX_HULL_COLLIDER"
export:
  formats:
    - "GLTF_2_0_GLB"
    - "FBX_2020"
    - "USDZ_1_0"
  coordinate_system: "RIGHT_HANDED_Y_UP"
  unit_scale: 1
  axis_conversion: "+Z_FORWARD"
  embed_textures: true
constraints:
  max_triangles: 10750
  max_texture_size: 2048
  max_material_slots: 3
  max_node_count: 8
  naming_rule: "M075_<SLUG>_<LOD>_<MAT>"
  validation: "GLTF_VALIDATOR_2_0"
mapping:
  design_doc: "models/product_studio_cad_game_controller/DESIGN.md"
  design_dir: "product_studio_cad_game_controller"
  model_asset: "assets/M075_game_controller.glb"
  manifest: "manifest.yaml"
  category_code: "C08"
---

## 速读

- 资产：M075 游戏手柄（Game Controller），类别 ELECTRONICS，用途 CONSUMER_GAMING_INPUT，风格 PRODUCT_STUDIO_CAD
- 几何：MANIFOLD_HARD_SURFACE，8600 三角面，5590 顶点，3 级 LOD
- 材质：3 槽，主色 #2A2E32，贴图 2048×2048
- 尺寸：0.16 × 0.1 × 0.06 m
- 动画：2 段（STICK_TILT 0-30 帧 @30fps；RUMBLE_LOOP 31-80 帧 @30fps）
- 导出：GLB（glTF 2.0），单位 1.0，模型 slug `game_controller`
- 限制：≤10750 三角面，≤2048 贴图，≤3 材质槽
