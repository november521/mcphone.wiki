# 附属一览

[首页](Home) ｜ [内建 App 一览](Apps) ｜ 附属开发看 [附属接口文档](Addon-API)

由第三方开发、基于 MCphone 的 App SPI 构建的模组。本页只做索引。

> **这些不是 MCphone 的一部分。** 它们各自独立发布、各自维护、各自授权，出了问题
> 请到其所属仓库反馈，不要开在 MCphone 的 Issues 里。装与不装、装哪些，由玩家和
> 服主自行判断。

---

## 已收录

| 附属 | 作者 | 做什么 | 许可 |
|---|---|---|---|
| [mcphone-deepseek](https://github.com/november521/mcphone-deepseek) | november521 | 手机里的 DeepSeek 对话 App，纯客户端 | MIT |
| [mcphone-minesweeper](https://github.com/ytbetafish/mcphone-minesweeper) | ytbetafish | 手机里的 Windows XP 扫雷：初/中/高级与自定义棋盘、英雄榜、? 标记、原版音效，纯客户端 | MIT |

`mcphone-deepseek` 是第一个基于 App SPI 的附属，用到 `IPhoneApp` + `IPhonePage` +
`PhoneCanvas` + `PhoneStyle`，独立仓库、结构完整，可作为新附属的起手样板 ——
[附属接口文档](Addon-API#有没有现成的例子)也指向它。

`mcphone-minesweeper` 用到 `IPhoneApp` + `IAppPriceProvider`，在[应用商店](App-Store)
里用 TNT 购买解锁，纯客户端。适配 Minecraft 1.21.1 / NeoForge 21.1.200+，硬前置
mcphone 1.10.2+；下载见 [Releases](https://github.com/ytbetafish/mcphone-minesweeper/releases) 与
[CurseForge](https://www.curseforge.com/minecraft/mc-mods/minesweeper-for-mcphone)；
介绍见 [MC 百科](https://www.mcmod.cn/class/31662.html)（已通过审核）。
Modrinth 已上传，仍在审核中，审核通过后补充链接（见[收录更新 #73](https://github.com/november521/mcphone/issues/73)）。

## 收录规则

开一个 [Issue](https://github.com/november521/mcphone/issues) 说明下列各项即可，
或直接改本页提 PR：

| 字段 | 要求 |
|---|---|
| 仓库地址 | 公开可访问 |
| 做什么 | 一句话，说清它在手机里加了什么 |
| 许可 | 仓库里要有 LICENSE |
| 适配范围 | 支持哪些 Minecraft 版本与加载器 |

收录只表示「它存在、能装」，**不表示 MCphone 审阅过其代码或为其行为背书**。
一个附属的实现类跑在玩家的客户端上，能做的事与任何模组无异。

长期无法构建、或仓库已删除的条目会从本页移除。

## 写一个附属

从[三分钟做一个 App](Addon-Quickstart) 开始，四步：加依赖、实现
[`IPhoneApp`](Addon-IPhoneApp)、登记 SPI、放语言文件与贴图。

动手之前先看一眼 [⚠ 非踩不可的坑](Addon-Pitfalls) —— 其中「客户端类型泄漏到服务端」
与「SPI 构造失败是静默的」两条，症状都不指向出问题的 App。

---

[首页](Home) ｜ [内建 App 一览](Apps) ｜ 附属开发看 [附属接口文档](Addon-API)
