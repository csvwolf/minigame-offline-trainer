# 我是如何使用 AI 研究小游戏的？两个 Skill 搞定工作流

敖天羽 · 去广告 Channel · 14 分 28 秒

[播放视频](https://www.bilibili.com/video/BV1Hh2EzoEDR/) · [打开课件](https://csvwolf.github.io/minigame-offline-trainer/) · [12 条提示词](prompts.txt) · [纯口播稿](narration.txt)

## 第 01 页｜小游戏离线研究与本地修改器

[视频 00:00](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=0) · [第 1 页课件](https://csvwolf.github.io/minigame-offline-trainer/#1)

大家好，我是敖天羽。欢迎回到去广告 Channel。

以前在去广告频道，大家拿到的是我做好的离线版和本地修改器。这次，我想把制作过程也分享给大家。

选好项目，交给 AI 分析，再自己动手验证，不用排队等我更新了。

上一期教程下架以后，我把几个实际项目里反复用到的步骤，整理成了一个 Skill。

这期就用两个 Skill，从安装和使用，讲到背后的原理。

## 第 02 页｜编程助手

[视频 00:36](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=36) · [第 2 页课件](https://csvwolf.github.io/minigame-offline-trainer/#2)

入门不要求会写代码。准备一个支持 Skill 和本地工具的编程助手，这里我用 Codex 演示。

## 第 03 页｜两个 Skill 的分工

[视频 00:45](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=45) · [第 3 页课件](https://csvwolf.github.io/minigame-offline-trainer/#3)

左边这张黄色卡带，是我写的小游戏 Skill，负责研究和适配。右边的 REA，负责辅助分析客户端。两个链接都在简介里。

## 第 04 页｜安卓模拟器是否必需？

[视频 00:56](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=56) · [第 4 页课件](https://csvwolf.github.io/minigame-offline-trainer/#4)

如果手里已经有网页项目，可以先用浏览器。需要安卓环境时再准备模拟器，不用提前给自己的手机 Root。

## 第 05 页｜安装小游戏 Skill

[视频 01:06](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=66) · [第 5 页课件](https://csvwolf.github.io/minigame-offline-trainer/#5)

打开简介里的第一个仓库，在 README 里找到安装说明。这里选方法二，只安装到当前项目。

## 第 06 页｜安装小游戏 Skill

[视频 01:17](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=77) · [第 6 页课件](https://csvwolf.github.io/minigame-offline-trainer/#6)

把链接和这段话一起发给 Codex。先检查有没有同名版本，避免覆盖。安装时，主文件和参考资料目录都要保留。

**提示词 01　安装小游戏 Skill**

```text
https://github.com/csvwolf/minigame-offline-trainer
请按 README 的方法二，把这个 Skill 安装到当前项目。
安装前先检查同名版本，已有安装请先告诉我，不要覆盖。
保留 SKILL.md 和完整的 references 目录。
完成后告诉我安装位置，以及如何在 Codex 中选中它。
```

## 第 07 页｜确认安装结果

[视频 01:28](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=88) · [第 7 页课件](https://csvwolf.github.io/minigame-offline-trainer/#7)

装好以后，在同一个项目里开个新对话。我用的是命令行版，输入美元符号，再打上 minigame，选中这个完整名称。

## 第 08 页｜安装 REA

[视频 01:37](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=97) · [第 8 页课件](https://csvwolf.github.io/minigame-offline-trainer/#8)

第二段用来安装 REA，同时配置它的 MCP 服务。先检查已有配置，确认后再改。重新连接，测试工具能否调用。

**提示词 02　安装 REA**

```text
https://github.com/morluto/rea
请按官方说明，为 Codex 安装 REA Skill 并配置 MCP。
先检查已有配置，列出需要改动的内容，等我确认后再执行。
已有安装无需重复配置。完成后说明如何重新连接。
重连后，请检查当前会话能否调用 REA 工具。
```

## 第 09 页｜没有游戏文件，直接委托制作

[视频 01:48](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=108) · [第 9 页课件](https://csvwolf.github.io/minigame-offline-trainer/#9)

手里没有游戏文件，也可以直接选中这两个 Skill。帮我把 B 站版《开局无限捡》做成能在安卓手机上玩的离线版。

**提示词 03　没有游戏文件，直接委托制作**

```text
$minigame-offline-trainer  $reverse-engineer-anything
帮我把 B 站版《开局无限捡》做成能在安卓手机上玩的离线版。
我手里没有游戏文件。你可能需要在模拟器里获取对应资源。
请在独立副本里完成适配和测试。需要我登录、提供材料或授权时，
再告诉我具体怎么配合。
```

## 第 10 页｜在模拟器里获取对应资源

[视频 02:00](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=120) · [第 10 页课件](https://csvwolf.github.io/minigame-offline-trainer/#10)

你可能需要在模拟器里获取对应资源。需要我登录、提供材料或授权时，再告诉我怎么配合。

## 第 11 页｜第一次分析之后，沿用已有记忆

[视频 02:11](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=131) · [第 11 页课件](https://csvwolf.github.io/minigame-offline-trainer/#11)

如果助手记得上次的设置，这次只要补充变化。比如，沿用之前的方案，再评估一下 iPhone 网页版，列出需要真机复测的项目。

**提示词 09　第一次分析之后，沿用已有记忆**

```text
沿用这个项目已经确认的功能和交付设置。
这次只增加一个 iPhone 网页版的可行性评估。
请先核对当前版本，列出需要在 Safari 真机复测的项目。
```

## 第 12 页｜已有测试副本，先评估能否完整离线

[视频 02:23](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=143) · [第 12 页课件](https://csvwolf.github.io/minigame-offline-trainer/#12)

如果已经有测试副本，可以把四件事写清楚。哪款游戏、哪个版本，想达到什么效果，手里有哪些材料，最后在哪台设备上运行。

比如这份《开局无限捡》的测试副本，我想在安卓手机上离线玩，完整保留原版玩法和流程。先帮我分析，哪些地方依赖联网，还缺什么，怎么验证？

**提示词 04　已有测试副本，先评估能否完整离线**

```text
$minigame-offline-trainer
请检查当前目录中我有权使用的《开局无限捡》测试副本。
我想在安卓手机上离线玩，完整保留原版玩法和流程。
先只分析。哪些功能依赖联网？还缺什么？怎么验证？
```

## 第 13 页｜需要 REA 时，限定分析范围

[视频 02:49](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=169) · [第 13 页课件](https://csvwolf.github.io/minigame-offline-trainer/#13)

换到《修真奇侠传》，我会让 REA 分析入口、配置和启动脚本，理清第一个场景的加载顺序。

**提示词 05　需要 REA 时，限定分析范围**

```text
$minigame-offline-trainer  $reverse-engineer-anything
我有《修真奇侠传》的本地授权测试材料。
请用 REA 分析入口、配置和启动脚本，整理首个场景的加载顺序。
分开写明静态分析能确认什么，哪些行为还需要运行验证。
```

## 第 14 页｜确认方案后，制作第一个版本

[视频 02:58](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=178) · [第 14 页课件](https://csvwolf.github.io/minigame-offline-trainer/#14)

回到《开局无限捡》。确认方案后，先在独立副本里做网页版。沿用原版界面，保留全部玩法和流程，暂时不加修改器。

第一轮先用新存档，测试挖掘、博物馆和结算。再重新进入，检查进度，其他功能也要逐项验证。

**提示词 06　确认方案后，制作第一个版本**

```text
$minigame-offline-trainer
按刚才确认的方案，在独立副本里先做离线网页版。
沿用原版界面，保留全部玩法和流程，先不加修改器。
用新存档先测挖掘、博物馆和结算，再检查进度和其余功能。
```

## 第 15 页｜AI 拒绝执行时如何处理？

[视频 03:21](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=201) · [第 15 页课件](https://csvwolf.github.io/minigame-offline-trainer/#15)

有时，AI 会拒绝执行部分任务。先确认具体原因。如果助手误解了任务，可以补充项目来源、授权范围和本地测试目标。如果缺少文件或工具，则需要先补齐环境。

同一项授权研究也可以在 Gemini 或 DeepSeek 上比较结果。不同模型的工具支持和使用规则各有差异，换用模型并不保证任务能够完成。

关于模型拒答与红队测试，可参考简介中的 Spiritual Spell 项目。

## 第 16 页｜增加一个可选功能

[视频 03:58](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=238) · [第 16 页课件](https://csvwolf.github.io/minigame-offline-trainer/#16)

比如，加一个自动完成任务的开关，默认关闭。打开以后，每完成一项就停下来，等我手动领奖。

**提示词 07　增加一个可选功能**

```text
在刚才的本地测试版里，加一个自动完成任务的开关。
默认关闭。开启后完成当前任务，等我手动领奖再继续下一项。
请分别验证打开、关闭和等待领奖时的行为。
```

## 第 17 页｜结果不符合预期，直接纠正

[视频 04:08](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=248) · [第 17 页课件](https://csvwolf.github.io/minigame-offline-trainer/#17)

如果奖励也被自动领取了，就明确告诉助手，领奖由我手动操作。等待期间余额不变，领取后只结算一次。

**提示词 08　结果不符合预期，直接纠正**

```text
现在任务完成后，奖励也被自动领取了。
我只需要自动完成，领奖由我手动操作，其他功能保持不变。
请复测等待期间余额不变，手动领取一次后只结算一次。
```

## 第 18 页｜验收并交付安卓版本

[视频 04:19](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=259) · [第 18 页课件](https://csvwolf.github.io/minigame-offline-trainer/#18)

网页版验证通过，再打包成安卓应用。浏览器、模拟器和真机，分别列出测试结果。没测过的标明未测，先别覆盖安装。

**提示词 12　验收并交付安卓版本**

```text
请将验证过的本地网页版打包成安卓 APK，保留网页版本。
分别列出浏览器、模拟器和真机的测试结果。没测过的标明未测。
先给我安装包和备份说明，暂时不要覆盖安装到手机。
```

## 第 19 页｜更改交付署名

[视频 04:32](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=272) · [第 19 页课件](https://csvwolf.github.io/minigame-offline-trainer/#19)

交付前，还可以改署名。比如这次适配用昵称小林，不显示个人主页。关于页、使用说明和交付包，这三处要一起更新。

游戏原作者、适配作者和 Skill 来源分别注明，保留免费、仅供学习、禁止售卖的声明。

**提示词 10　更改交付署名**

```text
这次本地适配的署名用我的昵称「小林」，不显示个人主页。
请同步更新关于页、使用说明和交付包。
保留原作者、Skill 来源和免费学习声明。
```

## 第 20 页｜联网游戏能做离线版吗？

[视频 04:55](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=295) · [第 20 页课件](https://csvwolf.github.io/minigame-offline-trainer/#20)

下面集中回答六个常见问题。

第一，联网游戏能否做成离线版？

这取决于服务器承担的功能。如果只是获取资源或同步存档，可以评估本地替代方案。

战斗、经济或进度主要由服务器计算的，单靠客户端很难还原。第一次建议选材料完整、核心玩法在本地的项目。

## 第 21 页｜本地修改器能在正式服用吗？

[视频 05:23](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=323) · [第 21 页课件](https://csvwolf.github.io/minigame-offline-trainer/#21)

第二，本地修改器能否用于在线游戏？

这套流程针对独立的本地副本，不能直接用于正式服。在线游戏中，画面和按键设置通常由客户端管理，角色资源和战斗结算则可能由服务器决定。

对于由服务器管理的数据，本地显示发生变化，不代表服务器接受了修改。下次同步时，界面仍可能恢复原值。涉及正式账号或多人对战，请使用游戏允许的功能。

## 第 22 页｜iPhone 可以用吗？

[视频 06:00](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=360) · [第 22 页课件](https://csvwolf.github.io/minigame-offline-trainer/#22)

第三，iPhone 用户如何使用？

可以先让 AI 评估网页版。需要确认游戏能否脱离原宿主，在 Safari 上实际检查触控、声音、保存和重新进入。

安卓安装包不能直接在 iPhone 上运行。

## 第 23 页｜模拟器正常，真机打不开？

[视频 06:19](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=379) · [第 23 页课件](https://csvwolf.github.io/minigame-offline-trainer/#23)

第四，模拟器运行正常，真机却无法启动，如何排查？

先备份存档，记下机型和复现步骤。浏览器看版本，内嵌网页看 WebView，原生应用看日志。

## 第 24 页｜电脑正常，安卓手机白屏

[视频 06:33](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=393) · [第 24 页课件](https://csvwolf.github.io/minigame-offline-trainer/#24)

比如，电脑上能进首页，小米十四，安卓十五，点开始就白屏。请核对网页组件和资源加载情况，保留存档，再补充日志。

**提示词 11　电脑正常，安卓手机白屏**

```text
同一份测试版在电脑浏览器可以进入首页，
但在小米 14、安卓 15 的安装包里，点开始后白屏。
请先核对应用使用的 WebView 版本和资源加载情况。
保留存档，不卸载或清数据。告诉我需要补充哪些脱敏日志。
```

## 第 25 页｜独立安装包也可以分析吗？

[视频 06:45](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=405) · [第 25 页课件](https://csvwolf.github.io/minigame-offline-trainer/#25)

第五，独立安装包也能分析吗？

可以。首先要确认包的类型。平台客户端可能只包含运行小游戏的宿主，具体游戏的代码和资源还要单独确认。

独立应用的技术栈也可能不同，能分析到哪一步取决于现有材料和可用工具。

## 第 26 页｜能分享给别人吗？

[视频 07:09](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=429) · [第 26 页课件](https://csvwolf.github.io/minigame-offline-trainer/#26)

第六，做好的版本可以分享给别人吗？

先确认代码和素材是否允许再分发。免费分享也需要符合授权范围。没有相应许可时，可以分享自己的分析过程和自制示例。

## 第 27 页｜Skill、记忆和工具如何配合

[视频 07:27](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=447) · [第 27 页课件](https://csvwolf.github.io/minigame-offline-trainer/#27)

接下来看原理。图里的编程助手，是怎么决定下一步做什么的？

从左边看，记忆里可以保留交付偏好，项目文档记下版本和已有结论。Skill 则说明每一步要检查什么，满足什么条件才能继续。

再看右边。助手调用工具，拿到返回结果，再决定继续执行，还是补充证据。

这些信息的有效期不同。交付平台的偏好可以沿用。客户端升级后，资源清单、存档字段和测试结果则需要重新核对。

## 第 28 页｜识别引擎与还原启动过程

[视频 08:09](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=489) · [第 28 页课件](https://csvwolf.github.io/minigame-offline-trainer/#28)

从左边的启动入口出发，先初始化平台，再启动引擎。这里分成两路，上面加载资源，下面读取存档。两边都准备好，才能进入首个场景。

文件名只能提供线索。WASM 是一种代码格式，很多引擎都可以使用。

判断具体引擎，还要结合加载器、数据容器、配置和运行时对象。异步加载的资源则要确认由谁发起、什么时候完成，后续哪个场景在等它。

在《修真奇侠传》项目中，Codex 编写并运行了采集和解包脚本，又调用 REA 对入口、配置和启动脚本做静态分析。

结合项目配置，可以确认它使用了 Cocos Creator。首个场景名为 login，随后加载本地剧情表进入菜单。单凭场景名称无法判断是否依赖联网登录。

## 第 29 页｜离线化的可行性

[视频 09:11](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=551) · [第 29 页课件](https://csvwolf.github.io/minigame-offline-trainer/#29)

离线后，游戏究竟会停在哪一步？把客户端发给服务器的请求分成三类，逐一检查，谁要用这个结果，没有它还能不能继续。

静态资源主要检查版本是否匹配、本地文件是否齐全。存档同步要确认哪一份数据是最终依据，是否存在本地未提交的变化。

涉及战斗和经济结算，还要看客户端有没有完整的规则和输入。

如果客户端只发出操作，最后收到一个结果，就算能读取这个结果，也未必能推导出计算过程。自行补写的规则需要明确标为本地实现。

## 第 30 页｜宿主兼容与 mock

[视频 09:58](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=598) · [第 30 页课件](https://csvwolf.github.io/minigame-offline-trainer/#30)

为什么接口返回了成功，游戏却可能卡住？看上面这条绿色的线。游戏发起加载，等资源准备好，再通过回调通知游戏读取。先后顺序很重要。

在测试环境里模拟外部接口，叫做 mock。除了返回正确的数据，还要保留回调发生的时机。

再看下面这条红线。资源还没加载完，回调就先到了。这时游戏去读，拿到的可能是个空对象。

同样，首次启动没有存档、读取失败、读到旧版本数据，可能分别对应初始化、重试和迁移。统一返回成功，会把这些分支合并掉，问题往往到下一次保存时才暴露。

## 第 31 页｜定位本地修改功能

[视频 10:51](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=651) · [第 31 页课件](https://csvwolf.github.io/minigame-offline-trainer/#31)

再看一次操作，怎样改变游戏状态。玩家触发操作，经过业务规则检查，中间的数量从四变成五。接下来还有两件事，刷新界面，写入存档。

配置描述初始值、上限和可选范围。运行时对象记录当前状态。界面可能只保存了格式化后的显示值。

存档则决定重新进入以后恢复什么。它们有时数值相同，作用完全不同。

因此会优先复用游戏原有的业务入口，让限制检查、状态更新和保存按原顺序进行。

还要注意对象的生命周期。切换场景后，上一局的对象即使还在内存里，也可能已经不再参与当前逻辑。

## 第 32 页｜时间与倍速

[视频 11:42](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=702) · [第 32 页课件](https://csvwolf.github.io/minigame-offline-trainer/#32)

倍速到底加快了什么？看这两条计时器，黄色记录真实经过的时间，绿色只记录博物馆的产银进度。这里把产银速度调到十倍。

假设每六十秒产一份银子。现实中过了六秒，绿色这条就走完了第一个周期。

十二秒乘以十，累计生产时间是一百二十秒。除以六十，正好产出两份，剩余时间为零。如果有零头，就留到下一次更新。

《开局无限捡》的博物馆只加快了产银。切换倍率时，要先按旧倍率结清已经过去的时间，再让新倍率作用于之后的区间。

暂停和离线收益，以及自然日刷新，各自按原来的规则处理。

## 第 33 页｜存档一致性

[视频 12:38](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=758) · [第 33 页课件](https://csvwolf.github.io/minigame-offline-trainer/#33)

旧存档为什么会覆盖新进度？看这两份快照。上面的旧快照先出发，写入却比较慢。下面的新快照后出发，反而先到。

给快照加上递增的版本号。新版本十二已经写入，旧版本十一才到达。这时就要拒绝旧写入。重新加载时，还要检查格式和数据完整性。

对于只能领取一次的奖励，余额和领取标记需要保持一致。两者分开落盘，中途退出就可能出现奖励已经到账、状态却仍然可领的情况。

测试时要覆盖重复操作、中断和重启，检查结果是否只发生了一次。

## 第 34 页｜离线基线与验收

[视频 13:28](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=808) · [第 34 页课件](https://csvwolf.github.io/minigame-offline-trainer/#34)

最后，用三组对照定位问题。左边保留原始流程，中间是没开修改功能的离线版，右边才打开目标功能。三组的版本、存档起点和操作顺序都要一致。

先比较左边和中间。如果只有离线版出错，检查资源、宿主接口和存档。再比较中间和右边。打开功能才出错，就查新增逻辑和触发时机。

断网验收要分别测试已有缓存和全新测试环境，覆盖首次启动、核心玩法、结算、重新进入和后续资源加载。网页、模拟器和真机各自记录，最后注明实际通过的范围。

## 第 35 页｜仓库与资料

[视频 14:14](https://www.bilibili.com/video/BV1Hh2EzoEDR/?t=854) · [第 35 页课件](https://csvwolf.github.io/minigame-offline-trainer/#35)

本期链接和提示词见视频简介。欢迎在二维码有效期内加入小游戏学习交流群。

感谢观看，欢迎一键三连。
