# 🎄 十字军的圣诞节：每天开启一扇新门
[meta]: <> (
timestamp: 2026-12-01
category: store
)

圣诞日历回来了，现已登陆 UCP3！圣诞节前每天开启一扇新门：每扇门都是一张手工制作的冬季地图，可选 Story、Normal 或 Hard 难度，每位 AI 领主都针对每个难度单独调校。第 1 扇门现已开启。

在 **商店** 选项卡中安装 **A Crusader's Christmas: Normal**（点击 ▸ 展开即可选择 Story 和 Hard）。

3.0.8 商店还带来了许多新模块。衷心感谢 Monsterfish 制作的雪景纹理和其中许多模块：Smooth Zoom, Smarter Walls, Smarter Buildings, Smarter Pathing, Smarter Recruits, Improved Siegeengines, Improved Tunnelers, Outpost Control, Gatehouse Fixes, Attack Move, Themed Buildings, Autosave, Build Over Workers, Map Editor Improvements。

---

# Modding Framework 3.0.8 版本发布
[meta]: <> (
timestamp: 2026-12-01
category: framework
)

UCP 3.0.8 现已发布！启动器会提供更新，需要 GUI 1.0.17 或更高版本。

- 游戏启动更快：AOB 扫描只搜索游戏本身，并缓存结果。
- 出错的扩展不再阻止其他所有扩展：错误信息会指明该扩展，只有依赖它的扩展会被跳过。
- 在启动器中开启 **允许运行多个游戏**，即可同时运行多个游戏。每个游戏写入各自的日志。
- 主菜单显示当前配置的摘要（digest）。
- 现在可以识别俄语游戏语言。
- 面向扩展作者的新函数和修复请见[发布说明](https://github.com/UnofficialCrusaderPatch/UnofficialCrusaderPatch3/releases/tag/v3.0.8)。

---

# GUI 1.0.17 版本发布
[meta]: <> (
timestamp: 2026-12-01
category: frontend
)

启动器 1.0.17 现已发布。[点此下载](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/releases/latest)。

- **商店：** 按名称、描述和标签搜索扩展，按标签筛选，从扩展系列中选择一种配置，并且即使扩展处于启用状态也能卸载。详情页显示依赖树。
- 描述可以包含分页、图片和彩色文字。
- 当某个扩展要求你的某项设置使用其他值时，启动器会自动应用，并以“旧值 → 新值”的形式显示每项更改。
- 在你移除存档所依赖的模块之前，启动器会先询问。
- **内容** 选项卡可以打开 ucp 文件夹或任何已安装的扩展。
- 新安装默认使用商店中的 UCP3 Basics + Fixes。

[完整更新日志](https://github.com/UnofficialCrusaderPatch/UCP3-GUI/wiki/Changelog#v1017)

---

# UCP-Recorder 现已上架商店！
[meta]: <> (
timestamp: 2026-09-11
category: store
)

UCP-Recorder 0.50.3 现已在 UCP 3.0.7 的商店中提供！安装并启用该扩展，即可录制单人和多人对局，然后从游戏内的对局历史中观看录像。多人对局录像也在单人模式下观看。

欢迎帮助我们测试：尝试不同的设置和扩展，保存并回放对局，并在 Discord 上反馈问题。请附上 Recorder 版本、已启用的扩展以及复现问题的步骤。

想帮助我们理解和改进游戏吗？欢迎为 [OpenSHC](https://github.com/sourcehold/OpenSHC) 项目贡献力量，支持团队和 UCP 的后续开发！

---

# ⚔️ 2025 年飞升 AI 锦标赛，正式开赛！🏆
[meta]: <> (
timestamp: 2025-08-06
category: community
)

各位模组制作者们，AI 创造力与战略的终极挑战现已到来！我们激动地宣布 **2025 年飞升 AI 锦标赛** 正式启动，现已开放初步提交！

本次大赛的目标不仅是创造出最强大的 AI，更是要将独特的角色赋予生命，从而带来有趣、富有策略性且令人难忘的对决。

参赛步骤如下：

1.  **安装官方插件：** 前往 UCP 商店并安装全新的 **飞升 AI 锦标赛插件**。这是测试您的 AI 是否符合锦标赛独特平衡性与初始条件的**必要步骤**。您可以在插件描述中或直接在 **[官方锦标赛 GitHub 页面](https://github.com/Krarilotus/Ascension-AI-Tournament/blob/main/locale/description-en.md)** 上阅读完整的规则手册。

2.  **满足初次提交期限：** 您必须在 **2025 年 8 月 20 日** 的初次截止日期前提交一个**功能完备的 AI**，以确保您的参赛席位。

**重要提示：** 初次提交并非最终版本！在锁定参赛席位后，您可以继续优化、调整和完善您的 AI。在锦标赛首轮开始前，我们都会允许您进行最终调整（最终锁定日期待定）。

此外，我们也在寻找社区成员来协助组织、赛事解说和数据统计。如果您有兴趣参与，请通过 Discord 联系我们！

我们迫不及不及待地想看到您将为战场带来哪些独一无二的角色！祝您改装愉快！

---

# 🌐 官网与社区 Wiki 正式上线！🎉
[meta]: <> (
timestamp: 2025-08-03
category: community
)

我们激动地宣布，我们的 **十字军非官方补丁 (UCP) 官网** 现已上线！
👉 [unofficialcrusaderpatch.com](https://unofficialcrusaderpatch.com)

作为官网的一部分，我们创建了一个**全新的 UCP Wiki**——该 Wiki 经过完全重建，将作为**文档、教程和模组知识的核心枢纽**。

这个 Wiki 的未来取决于我们**共同**的努力。我们邀请整个社区：
- 🧾 在网站上阅读和探索 Wiki 页面
- 🛠️ 通过向 GitHub 仓库提交 **Pull Requests** 来做出贡献
- ✅ 寻找 `TODO` 标记作为切入点，或添加您自己的相关内容

📚 **Wiki GitHub 仓库：** [UCP-Wiki](https://github.com/UnofficialCrusaderPatch/UCP-Wiki/)

帮助我们发展这一资源，共同塑造 UCP 模组社区的未来！

---

# UCP 团队目前没有为《决定版》开发补丁的计划
[meta]: <> (
timestamp: 2025-02-27
category: community
)

根据我们对试玩版的研究，我们得出结论：为《决定版》(DE) 制作 UCP 将意味着我们几乎要从零开始。由于技术原因，我们无法有效地开发和测试我们的模组，并且我们想要修改的游戏文件在《决定版》中变得更加难以访问。因此，就目前情况而言，我们不会为《决定版》开发 UCP。

我们已经联系了萤火虫工作室 (Firefly)，但您可能知道，萤火虫工作室与 UCP 团队在《决定版》上不会有任何合作。萤火虫工作室声称他们致力于让模组制作尽可能简单，虽然这在完整版中可能属实，但就目前的试玩版而言，情况恰恰相反。

我们将不得不拭目以待，看看为《决定版》的完整版制作模组的可行性有多大。因此，我们目前没有为《决定版》开发 UCP 补丁，如果目前的情况在完整版中保持不变，那么《决定版》将不会有 UCP。

[![UCP_Official](https://discordapp.com/api/guilds/426318193603117057/widget.png?style=shield)](https://discord.gg/P9dkF38Q2t)

---

# 更新：“烈焰女将” AI 已更新！
[meta]: <> (
timestamp: 2024-01-24
category: store
)

“烈焰女将” AI 包中已新增一位 AI 角色：“莎拉·凯瑞甘”！

---

# 新增内容：🏰 Nevikov 社区 AI 包 与 Hacksülze 的“新统治者”模组包 🎉
[meta]: <> (
timestamp: 2024-12-26
category: store
)

两款专为《要塞：十字军东征》粉丝打造的重磅内容刚刚登陆商店：

- **Nevikov 社区包**：深入体验由社区顶尖作者精心制作的 **16 位高品质 AI**。每个角色都拥有独特的策略和个性，非常适合 AI 对战或挑战玩家决斗。探索一个平衡且身临其境的中世纪体验！

- **Hacksülze 的“新统治者”模组包**：用一套全新的**历史与恶搞角色**替换 12 位原版 AI，包含视频讯息、语音（仅德语）和独特的城堡设计。享受从休闲娱乐到极限挑战的多种难度！

立即下载这些激动人心的附加内容，提升您的十字军游戏体验！🎮

---

# 新增内容：⚔️ 飞升多人游戏扩展 🛡️
[meta]: <> (
timestamp: 2024-12-10
category: store
)

**飞升扩展系列** 现已登陆商店！快来体验 **飞升多人游戏** 扩展，它旨在带来一个全新的多人游戏时代：

- **飞升 AI：** 精心设计的高效 AI 对手，助您称霸战场。

- **飞升地图：** 从 **95 张多样化的地图**中选择，非常适合多人游戏或 AI 对战。

- **飞升平衡性：** 受萤火虫工作室 (Firefly) 设计理念启发，对游戏进行全面调整，使每个建筑和单位都具有更有意义的用途。

- **飞升 AI 平衡性：** 单人游戏爱好者的理想选择，提供经过精细调整的 AI，带来更有趣、更具挑战性的游戏体验。

**要进行多人游戏**，您可以下载 [GameRanger](https://www.gameranger.com)，或者，如果您只想和朋友一起玩，可以试试 [Radmin VPN](https://www.radmin-vpn.com) 这款本地局域网模拟器，实现无缝连接！

**请注意：** **飞升多人游戏** 扩展只能单独使用，或与材质升级和经过调整的生活质量 (QoL) 选项一起使用。而 **飞升 AI 平衡性** 则可以与您选择的所有其他扩展兼容！

---

# UCP Discord 服务器回归了！
[meta]: <> (
timestamp: 2024-10-10
category: community
)

Discord 无法修复恶意入侵者对我们心爱的 UCP 社区服务器造成的损害。

我们现在正从零开始重建它！快来加入我们吧！
[![UCP_Official](https://discordapp.com/api/guilds/426318193603117057/widget.png?style=shield)](https://discord.gg/P9dkF38Q2t)

---

# GUI 1.0.6 版本发布
[meta]: <> (
timestamp: 2024-10-05
category: frontend
)

GUI 发布了新版本！

新版本增加了一个“新闻”栏目，我们可以在这里向您通报新内容和新版本。

它还修复了一个重大错误，该错误曾在激活扩展时导致已启用扩展列表中的顺序被打乱。
现在这种情况应该不会再发生了。请注意，列表中位置较高的扩展可以覆盖位置较低的扩展的配置。

---

# 新增内容：烈焰女将
[meta]: <> (
timestamp: 2024-09-29
category: store
)

我们推出了一个新扩展：烈焰女将。它包含了由 Azula 创作的 AI！使用 “Fiery Ladies” 扩展包即可快速上手。
或者，您也可以仅使用 “Fiery Ladies AI” 扩展来自行配置 AI。祝您玩得开心！

---

# UCP Discord 服务器遭到恶意攻击
[meta]: <> (
timestamp: 2024-09-25
category: community
)

我们的 UCP Discord 服务器遭到了一名恶意用户的入侵和攻击。

我们正在与 Discord 支持服务联系，以期恢复我们的服务器。

当我们建立好新服务器后，会在这里发布新的新闻消息通知您。

在此期间，您可以加入旧的服务器，我们也会在该服务器上通知您关于新服务器的消息。

[![UCP_Official](https://discordapp.com/api/guilds/426318193603117057/widget.png?style=shield)](https://discord.gg/P9dkF38Q2t)

---

# 新增内容：单位奔跑
[meta]: <> (
timestamp: 2024-09-08
category: store
)

我们推出了一个新扩展：单位奔跑。通过这个扩展，现在可以
使链甲兵在与其他单位混编时奔跑起来。以前他们是被迫行走的。
它还支持通过 AIC（AI 角色）文件和 aiSwapper 为每个 AI 单独设置此功能。

---

# 模组框架 3.0.4 版本发布
[meta]: <> (
timestamp: 2024-09-05
category: framework
)

模组框架发布了新版本！

## 修复
- 修复了 `luaListFiles` 返回的文件列表被限制在 255 或 127 个元素的问题
- 默认搭载 module files@1.1.0
- 由于 GUI 中已引入商店，不再默认搭载所有模块