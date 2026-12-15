# Love in NWAFU · 西农校园恋爱游戏

A short campus visual novel built with Ren’Py. This repository contains the public v0.1 demo.

**Ren’Py 8.3.7**　·　[序章](game/content/teaser.rpy)　·　[第一天](game/content/day01.rpy)　·　[素材登记](docs/day01/04-source-register.md)

以西北农林科技大学校园生活为背景的单机视觉小说，计划支持玩家制作 MOD。

当前阶段：已有可运行的试玩版（v0.1-demo）——标题菜单、约 1 分钟的序章预告、动物医学院「第一天」完整流程（含一次四选一的专业小知识互动）。背景与立绘仍是占位素材，正式美术、音乐尚未开始。

## 如何运行

1. 将项目解压到 Ren'Py 启动器的项目目录中，确认项目根目录下可见 `game/script.rpy`。在 Ren'Py 8.3.7 中选择该项目并启动。
2. 标题界面选择「开始游戏」进入第一天，或选择「预告 Demo」查看序章预告。
3. 开始游戏后可修改主角姓名，默认「白行简」。

剧情与对白在 `game/content/` 下的 `.rpy` 文件里，改完保存即可重新运行；`game/saves/`、`game/cache/` 是运行产生的存档与缓存，不随仓库提交。

<details>
<summary><strong>查看第一版创作资料与目录导航</strong></summary>


- [文件夹导航：什么放在哪里](docs/project/folder-guide.md)
- [当前已确认设定与待定事项](docs/project/current-scope.md)
- [人物目录](characters/README.md)
- [对话资料归档方式](docs/project/conversation-intake.md)
- [第一天场景与内容范围](docs/day01/01-story-outline.md)
- [素材清单、优先级与验收标准](docs/day01/02-asset-checklist.md)
- [给创作者的资料填写模板](docs/day01/03-input-template.md)
- [素材来源与许可登记](docs/day01/04-source-register.md)
- [已找到的校园地图与实景参考](docs/day01/05-campus-references.md)
- [素材目录和命名约定](assets/README.md)

先用占位素材完成约 10～15 分钟的流程，再替换正式素材。学院名称、校园位置、课程安排和人物设定以核实后的资料为准。

</details>

## 素材与许可

个人照片、未核实许可的参考图和私人故事应保留在被忽略的 `private/` 目录，公开模板不填写私人信息。

仓库中的 `assets/` 只收录确认可随项目分发的素材。引擎安装文件、存档和构建产物不入库。

本项目尚未选择代码开源许可证和原创内容二创许可；公开仓库不代表第三方素材自动获得再分发授权。正式发布前会分别明确。
