# oss-fix-requests · 用富余 AI 额度帮开源项目修 Bug

起源于 V2EX 帖子：[手头 Claude Ultra / Google Ultra / ChatGPT 周期末尾常有富余额度，免费帮 V 友的开源项目修 Bug / 提 PR](https://www.v2ex.com/t/1265750)。
回帖里需求越来越多，楼里也有其他朋友愿意出额度（感谢 @shakeyo 提议建仓库）。所以把需求搬到这里：**谁都能提，谁都能接，进度大家都看得到**。

## 我想请人帮忙（提需求）

1. 点 [New issue → 修 Bug / 提 PR 需求](../../issues/new/choose)，按表单填：仓库链接、要做什么、怎么算做完、怎么跑测试。
2. 写得越具体越容易被接：能复现的步骤、期望结果、跑测试的命令。
3. 有人接了会在 issue 里留言，提了 PR 会贴链接。PR 在你的仓库里，合不合由你决定。

## 我有富余额度（接需求）

1. 在 [待认领](../../issues?q=is%3Aopen+label%3A%E5%BE%85%E8%AE%A4%E9%A2%86) 里挑一条，留言「认领」并写大概什么时候能给结果，避免撞车。
2. 去原仓库提 PR 或 issue 报告，把链接贴回这里。
3. 认领后 3 天没动静就算放弃，别人可以接。

## 状态标签

| 标签 | 意思 |
|---|---|
| 待认领 | 新需求，还没人接 |
| 处理中 | 有人认领了 |
| 已提交 | PR / 报告已经提到原仓库 |
| 已完成 | PR 已合并或需求方确认解决 |
| 需补充 | 信息不够，等需求方补 |
| 不接 | 不是开源项目修改、违法违规、或明显超出范围 |

## 约定

- 只接**开源项目**的代码改动、测试、代码审查、排查报告，不接闭源外包、刷机破解、账号借用。
- 提交的 PR 要能跑通原仓库的测试；AI 生成的改动由认领人自己看过、跑过再提。
- 需求方不欠任何人人情，觉得有用给原仓库点个 star 就好。

## 已完成的（来自 V2EX 帖子）

| 需求 | 结果 |
|---|---|
| jqssun/darwin-bt-remote：Classic 蓝牙鼠标卡顿 | [PR #20](https://github.com/jqssun/darwin-bt-remote/pull/20) |
| fonecc/skill-trigger：补 CLI 单测、边界排查 | [PR #1](https://github.com/fonecc/skill-trigger/pull/1)（已合并） |
| lengyuqu/ironforge：业务流程与缺失页面排查 | [Issue #78](https://github.com/lengyuqu/ironforge/issues/78) |
| allstoalls/pcc：str 判断函数支持 Unicode（#218） | [PR #224](https://github.com/allstoalls/pcc/pull/224)（已合并） |
| hibetterheyj/pdf-ocr-translate：链路优化与翻译质量 | [Issue #1](https://github.com/hibetterheyj/pdf-ocr-translate/issues/1) |
| ivan7wl/cc_task：协程库深度审查 | [Issue #2](https://github.com/ivan7wl/cc_task/issues/2) |
| iKeepLearn/db-back-tool：自动安装 p7zip | [PR #3](https://github.com/iKeepLearn/db-back-tool/pull/3) |
