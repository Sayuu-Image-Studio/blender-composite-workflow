---
name: blender-skills
description: >-
  Blender 5.2 LTS / 5.3 技术美术全流程技能路由与无头工具链（bpy 脚本、45 个 CLI 工具）。
  在涉及建模、硬表面、雕刻、重拓扑/UV、PBR 材质、贴图烘焙、几何节点、3D 高斯泼溅、
  角色绑定、形态键、动画、服装、毛发、游戏优化/LOD、FBX/GLB/USD 导出验证、
  相机取景、布光、Cycles/EEVEE 渲染、合成、NPR 风格化、地形环境、天气特效、
  物理模拟、视频剪辑、Blender 插件开发、批处理与资产 QA 时激活并按需加载子模块。
license: MIT
metadata:
  source: EL4CTEO/blender-skills
  version: "2.1.2"
  bundled_modules: 28
---

# Blender 技术美术技能路由（28 个子模块 / 45 个无头工具）

本目录将 `EL4CTEO/blender-skills` v2.1.2 的 28 个专业子技能统一收纳于 `modules/` 中，面向 **Blender 5.2 LTS 与 5.3**（本机已验证 Blender 5.3.1 与全局环境变量 `BLENDER_EXE`）。

## 1. 渐进式路由原则

- **不要一次读完所有模块**：根据用户当前任务，从下方路由表中挑选 **1–2 个最相关的子模块**，只读取对应的 `modules/<skill>/SKILL.md` 及按需查阅其 `references/`。
- **多阶段工程或 API 疑难先读核心模块**：先读 [blender-core](modules/blender-core/SKILL.md)；涉及多阶段交接、Blender 5.x API 变更或 `bpy` 常用写法时，按需阅读：
  - [workflows.md](modules/blender-core/references/workflows.md)（多阶段流程交接）
  - [api-changes-5x.md](modules/blender-core/references/api-changes-5x.md)（5.2/5.3 API 变更与 5.3.1 补丁说明）
  - [bpy-patterns.md](modules/blender-core/references/bpy-patterns.md)（安全 `bpy` 代码模式）

### 与工作区其他技能及插件的分工

| 任务类型 | 优先使用 |
|---|---|
| 直接查看、创建、修改当前**已打开的实时 Blender 视口** | 全局 **Blender** 官方插件（Blender Lab MCP） |
| 静帧海报 / 实拍合成的**导演策划、构图审美、盲评验收** | 工作区顶层技能：`shot-development`、`art-director`、`render-review`、`poster-finish`、`light-and-proxy`、`environment-build`、`asset-sourcing`、`blender-scene-polish` |
| 具体 **3D 技术美术工艺、无头 CLI 批处理工具、资产/导出质检与 `bpy` 规范** | 本路由技能及其下属 `modules/*` 子模块 |

---

## 2. 统一无头 CLI 工具入口

所有 45 个无头工具统一通过核心调度脚本运行：

```text
.agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py
```

> **路径替换提示**：各子模块 `SKILL.md` 中的命令示例若写作 `skills/blender-core/scripts/run_in_blender.py`，在本工作区调用时统一替换为 `.agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py`。调度器会自动发现同级 `modules/blender-*/scripts/*.py` 下的全部 45 个工具，并优先读取环境变量 `BLENDER_EXE`。

常用命令：

```bash
# 列出全部 45 个可用无头工具
python .agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py --list

# 查看实际解析到的 Blender 可执行文件路径
python .agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py --which

# 查询某个工具的真实参数 JSON Schema
python .agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py --tool qa_check -- --help

# 在已有 .blend 上执行检查，并在 pass!=true 时返回退出码 3
python .agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py --blend input.blend --tool qa_check --require-pass -- --objects Chair

# 从空白场景启动（不含默认立方体/相机/灯光）
python .agents/skills/blender-skills/modules/blender-core/scripts/run_in_blender.py --empty --tool env_report -- --limit 10
```

退出码含义：`0` 正常执行（检查类仍需读 JSON 中 `pass` 字段）；`1` Blender/脚本执行失败；`2` 参数错误或未找到 Blender；`3` 启用了 `--require-pass` 且最终结果 `pass` 不为 `true`。

---

## 3. 子模块分类路由表（28 模块）

### 核心与基础管线

| 任务意图 / 触发场景 | 子模块文档 | 无头工具（`--tool`） |
|---|---|---|
| 构建信息检查、调度工具、多阶段规划与 5.x API 迁移 | [blender-core](modules/blender-core/SKILL.md) | `env_report` |
| 单位、命名、原点、集合、变换审计与外部库/链接检查 | [blender-scene-setup](modules/blender-scene-setup/SKILL.md) | `scene_audit` |
| 网格穿插/破面/翻转法线/UV/权重/贴图缺失检查与多角度审查图 | [blender-asset-qa](modules/blender-asset-qa/SKILL.md) | `qa_check`, `review_shots` |
| 批量转换、文件夹清单盘点或对多份文件分片运行脚本 | [blender-pipeline-automation](modules/blender-pipeline-automation/SKILL.md) | `batch_process` |
| 编写/调试 Blender 扩展插件、校验清单与注册卸载测试 | [blender-addon-development](modules/blender-addon-development/SKILL.md) | `check_addon` |

### 建模、拓扑与程序化

| 任务意图 / 触发场景 | 子模块文档 | 无头工具（`--tool`） |
|---|---|---|
| 硬表面道具/机械/家具：倒角、布尔、细分、加权法线与修整着色 | [blender-hardsurface-modeling](modules/blender-hardsurface-modeling/SKILL.md) | `apply_stack` |
| 有机生物雕刻、Multires 细节、体素重网格与高模准备 | [blender-sculpting](modules/blender-sculpting/SKILL.md) | `sculpt_ops` |
| 重拓扑、UV 展开、岛屿打包、纹素密度（px/m）与光照贴图 | [blender-retopology-uv](modules/blender-retopology-uv/SKILL.md) | `auto_retopo`, `uv_pack`, `texel_density` |
| 几何节点（Geometry Nodes）程序化修改器、字段属性与 JSON 构树 | [blender-geometry-nodes](modules/blender-geometry-nodes/SKILL.md) | `gn_builder` |
| 地形生成、按坡度/高度散布植被岩石与模块化建筑接缝检查 | [blender-environment-kits](modules/blender-environment-kits/SKILL.md) | `terrain`, `scatter`, `kit_check` |
| PLY/SPZ 3D 高斯泼溅扫描导入、点数预算、裁切与过滤（5.3 原生） | [blender-gaussian-splats](modules/blender-gaussian-splats/SKILL.md) | `splat` |

### 材质与贴图

| 任务意图 / 触发场景 | 子模块文档 | 无头工具（`--tool`） |
|---|---|---|
| Principled BSDF、ORM/法线/粗糙度、做旧磨损锈迹与贴花 | [blender-pbr-materials](modules/blender-pbr-materials/SKILL.md) | `build_pbr_material`, `smart_material`, `decal` |
| Cycles 烘焙法线、AO、曲率、厚度、ID 图及高模烘低模/程序化烘贴图 | [blender-texture-baking](modules/blender-texture-baking/SKILL.md) | `bake_maps` |

### 角色、绑定与动画

| 任务意图 / 触发场景 | 子模块文档 | 无头工具（`--tool`） |
|---|---|---|
| Rigify/骨骼绑定、权重传递、关节变形检查与极限姿态测试 | [blender-character-rigging](modules/blender-character-rigging/SKILL.md) | `rigify_build`, `bind_mesh`, `stress_poses`, `rig_check` |
| 面部形态键（ARKit/口型/表情）、镜像与实际形变校验 | [blender-facial-shapekeys](modules/blender-facial-shapekeys/SKILL.md) | `shapekeys` |
| 关键帧/动作烘焙、Mixamo/BVH 重定向与循环动画接缝检查 | [blender-animation](modules/blender-animation/SKILL.md) | `retarget`, `bake_action`, `loop_check` |
| 服装贴合、权重转移、遮挡面隐藏与穿模检测 | [blender-clothing](modules/blender-clothing/SKILL.md) | `garment` |
| 头发/毛发/胡须曲线梳理、簇状卷曲与游戏发片 | [blender-hair-grooming](modules/blender-hair-grooming/SKILL.md) | `groom` |

### 镜头、灯光、渲染与后期

| 任务意图 / 触发场景 | 子模块文档 | 无头工具（`--tool`） |
|---|---|---|
| 新建/校验相机取景、安全框、跨帧裁切与留白检查 | [blender-camera-framing](modules/blender-camera-framing/SKILL.md) | `camera_frame` |
| 影棚布光、HDRI 环境、三点布光、产品背景与转台动画 | [blender-lighting-lookdev](modules/blender-lighting-lookdev/SKILL.md) | `turntable` |
| Cycles/EEVEE/Workbench 渲染、GPU 探测、降噪、采样、EXR 与 MP4 | [blender-rendering](modules/blender-rendering/SKILL.md) | `render_batch` |
| 合成器节点检查、实拍底图 Alpha 合成、曝光饱和度与辉光 | [blender-compositing](modules/blender-compositing/SKILL.md) | `composite` |
| 动漫/卡通/赛璐璐风格化着色、轮廓描边与 Grease Pencil Line Art | [blender-stylized-npr](modules/blender-stylized-npr/SKILL.md) | `toon_setup` |
| 晨昏/夜景天空、体积雾、雨雪灰烬、湿润水洼与闪电特效 | [blender-weather-fx](modules/blender-weather-fx/SKILL.md) | `scene_mood`, `precipitation`, `surface_weather`, `lightning` |
| VSE 视频剪辑、音频合成与实时 Clip Editor 相机反求 | [blender-video-editing](modules/blender-video-editing/SKILL.md) | `vse_edit`（另有实时专用 `track_camera`） |

### 物理与游戏交付

| 任务意图 / 触发场景 | 子模块文档 | 无头工具（`--tool`） |
|---|---|---|
| 布料解算、刚体碰撞、软体、流体烟雾与缓存烘焙 | [blender-simulation](modules/blender-simulation/SKILL.md) | `sim_setup` |
| 面数/DrawCall/贴图预算统计、网格精简、LOD 与碰撞体规划 | [blender-game-optimization](modules/blender-game-optimization/SKILL.md) | `mesh_stats`, `make_lods` |
| 导出 FBX/GLB/USD 至 Unity/Unreal/Godot/Roblox/Web 并回导验收 | [blender-export-pipelines](modules/blender-export-pipelines/SKILL.md) | `export_asset`, `check_export` |

---

## 4. 常见复合工作流快速路由

1. **硬表面 / 游戏道具交付**：`blender-hardsurface-modeling` → `blender-retopology-uv` → `blender-texture-baking` → `blender-game-optimization` → `blender-asset-qa` → `blender-export-pipelines`
2. **产品静帧 / 场景渲染**：`blender-scene-setup` → `blender-pbr-materials` → `blender-camera-framing` → `blender-lighting-lookdev` → `blender-rendering` → `blender-compositing`（涉及完整海报/实拍合成时叠加工作区 `shot-development` / `render-review` / `poster-finish`）
3. **角色绑定到动画导出**：`blender-character-rigging` → `blender-clothing` / `blender-facial-shapekeys` → `blender-animation` → `blender-export-pipelines`（使用 `check_export --track-vertices` 逐帧核对变形）
4. **资产库批量质检与转格式**：`blender-pipeline-automation` 搭配 `blender-asset-qa` 或 `blender-game-optimization`
