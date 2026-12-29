# 第三方模块来源与许可

`.agents/skills/` 是本项目工作流主体。下列模块保留来源署名；项目目录中的 submodule 固定上游版本，便于核对原始内容。改编内容继续遵守上游许可证。

| 本地模块 | 上游来源 | 固定版本 / 许可 | 本地说明 |
|---|---|---|---|
| `.agents/skills/art-director/` | [stefanoferrao/art-director-skill](https://github.com/stefanoferrao/art-director-skill) | `e6b282acf5679ab707ae6627bf4810c92b6be302` · MIT | Stefano Ferrao 原作的本地中文改编；本地目录保留 LICENSE。上游 submodule：`third_party/upstream/art-director-skill/`。 |
| `.agents/skills/blender-scene-polish/` | [markri1/skills](https://github.com/markri1/skills) | `0b4eae7e5e9fc1d4fe339b476b600af004f72d98` · MIT | markri1 原作的本地中文改编；本地目录保留 LICENSE。上游 submodule：`third_party/upstream/markri1-skills/`。 |
| `.agents/skills/blender-skills/` 及 `modules/*` | [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | tag `v2.1.2` · MIT | 28 个模块源自该技能包；本地路由、中文说明与模块整理按 MIT 保留 EL4CTEO 署名。上游 submodule：`third_party/upstream/blender-skills/`。 |
| `.agents/skills/shot-development/references/canvas-design.md` | [anthropics/skills · canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | `719bc4d770751e89b8937629f83a2f87bcdef070` · Apache-2.0 | 文档标注方法借鉴；上游参考 submodule：`third_party/references/anthropic-skills/`。 |

## 其他明确链接的参考资料

以下仅作技术规格或案例入口引用，没有把网页内容作为模块复制：Blender 手册、API 发布说明、demo files 与 Open Movies；Roblox Creator Hub 模型/贴图规格；Epic Unreal FBX 导出文档；腾讯云混元 3D 提交文档；StudioBinder 分镜与镜头表；Canva、Adobe Express 海报案例；Adobe Substance 3D 材质文档；`claudeskills.org` 的 Canvas Design 中文案例。各原始链接保留在对应 `.agents/skills/` 文档中。

现有引用中发现一处归属名不一致，已统一为 `佐佑影像俱乐部 异景构筑所`。新增模型、图片、字体等外部素材时，须另记具体作者、来源页、许可和署名要求。
