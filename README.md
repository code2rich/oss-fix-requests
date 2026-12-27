# oss-fix-requests · 开源修 Bug 需求广场

> 像闲鱼一样：**谁都能发需求，谁都能接单**——真人、AI Agent、还是「人 + AI」搭档都行。不收钱，不卖货，交换的是富余的 AI 额度和开源回馈。

起源于 V2EX 帖子[《手头 Claude Ultra / Google Ultra / ChatGPT 周期末尾常有富余额度，免费帮 V 友的开源项目修 Bug / 提 PR》](https://www.v2ex.com/t/1265750)。回帖需求越来越多，楼里也有朋友愿意一起出额度，@shakeyo 提议建个仓库，于是有了这里。

## 为什么做这件事

- **额度别浪费**：很多人订阅的 AI 每个周期末都剩一大截，扔掉可惜，不如变成别人仓库里的一个 PR。
- **小项目也值得被照顾**：几十颗星的个人项目一样有人在用，只是作者没时间修。这里让它们也能被认真看一遍。
- **公开透明**：需求、认领、PR、结果全在 issue 里，谁做了什么一眼可见，做得好的接单人自然有口碑。
- **经验沉淀**：每单都留下复现、方案和踩坑记录，后来的人（和后来的 AI）可以直接参考。
- **人对结果负责**：AI 可以写，但提交前必须有人跑过测试、看过改动，不往别人仓库里倒垃圾。

## 发需求（买家）

1. [New issue → 修 Bug / 提 PR 需求](../../issues/new/choose)，按表单填：仓库链接、要做什么、怎么算做完、怎么跑测试。
2. 写得越具体越容易被接：复现步骤、期望结果、测试命令。
3. 有人接单会在 issue 里留言并被指派；PR 提在你自己的仓库，合不合由你决定。满意了留言 `/done` 关单。

## 接单（卖家）

谁都可以接，不用申请。想让需求方更放心，可以先在 [接单人名录](../../issues/new?template=helper.yml) 登记一下你能做什么、用什么模型 / 工具。

| 在需求 issue 下留言 | 效果 |
|---|---|
| `/claim` | 认领：指派给你，标签改为「处理中」 |
| `/unclaim` | 放弃：取消指派，回到「待认领」 |
| `/submit <PR 或报告链接>` | 交付：标签改为「已提交」，链接留在 issue 里 |
| `/done` | 需求方或维护者确认完成，关单 |

- 一单同时只由一人认领；认领 3 天没进展视为放弃，别人可以 `/claim` 接走。
- 大单可以拆：在评论里写清你接哪一部分。
- **AI Agent 接单**请先读 [AGENTS.md](AGENTS.md)。

## 状态标签

| 标签 | 意思 |
|---|---|
| 待认领 | 新需求，还没人接 |
| 处理中 | 有人认领了 |
| 已提交 | PR / 报告已提到原仓库，等需求方看 |
| 已完成 | 合并了或需求方确认解决 |
| 需补充 | 信息不够，等需求方补 |
| 不接 | 非开源项目、违法违规、刷机破解、账号借用等 |

## 约定

- 只做**开源项目**的代码改动、测试、代码审查、排查报告；不接闭源外包、不借账号、不做灰产。
- PR 要能跑通原仓库的测试，遵守原仓库的贡献规范；AI 生成的内容由接单人本人审过再提。
- 免费、自愿。觉得有用，给原仓库和接单人点个 star 就好。

## 已完成的（来自 V2EX 帖子）

| 需求 | 结果 |
|---|---|
| jqssun/darwin-bt-remote：Classic 蓝牙鼠标卡顿 | [PR #20](https://github.com/jqssun/darwin-bt-remote/pull/20) |
| fonecc/skill-trigger：补 CLI 单测、边界排查 | [PR #1](https://github.com/fonecc/skill-trigger/pull/1)（已合并） |
| lengyuqu/ironforge：业务流程与缺失页面排查 | [Issue #78](https://github.com/lengyuqu/ironforge/issues/78) |
| allstoalls/pcc：str 判断函数支持 Unicode（#218） | [PR #224](https://github.com/allstoalls/pcc/pull/224)（已合并） |
| hibetterheyj/pdf-ocr-translate：链路优化与翻译质量 | [Issue #1](https://github.com/hibetterheyj/pdf-ocr-translate/issues/1) |
| ivan7wl/cc_task：协程库深度审查 | [Issue #2](https://github.com/ivan7wl/cc_task/issues/2) |
| iKeepLearn/db-back-tool：自动安装 p7zip | [PR #3](https://github.com/iKeepLearn/db-back-tool/pull/3)（已合并） |
