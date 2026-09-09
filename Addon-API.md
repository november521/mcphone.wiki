# 附属接口文档

[首页](Home) ｜ [使用手册](Manual) ｜ 下一页：[三分钟做一个 App](Addon-Quickstart)

给附属模组开发者：做一个手机 App、画在手机屏幕里、往应用商店里塞东西、给操作定个价。

App 系统通过 SPI 开放，你的模组不需要被 MCphone 感知也能往手机里装 App。**内建 App 走的是同一套机制**，没有走后门。

| 项 | 值 |
|---|---|
| 对外包 | `com.november.mcphone.api` |
| API 代号 | `MCphoneApi.VERSION = 1` |
| 兼容承诺 | [五条](Addon-Compat#五条兼容承诺) |
| 构建 | NeoForge + ModDevGradle |

> **只有 `com.november.mcphone.api` 这一个包对外。** 其余（`core`、`feature`、`compat`、`util`）都是内部实现，
> 随时会改名会消失，别引用。这条规矩写在
> [`MCphoneApi`](https://github.com/november521/mcphone/blob/main/shared/src/main/java/com/november/mcphone/api/MCphoneApi.java) 的第五条里。
> 唯一的例外是[浏览器后端](Addon-Browser-Backend)，那一页专门交代它为什么还在 `feature` 下。

## 本文档分几页

| 页面 | 内容 |
|---|---|
| [三分钟做一个 App](Addon-Quickstart) | 依赖、四个方法、SPI 文件、语言与贴图 |
| [`IPhoneApp`](Addon-IPhoneApp) | 一个 App 的全部方法：签名、默认值、调用时机 |
| [`IPhonePage` / `PhoneCanvas` / `PhoneStyle`](Addon-IPhonePage) | 把界面画在手机屏幕**里** |
| [`IAppSource` / `AppInfo`](Addon-Store) | 自定义应用商店来源 |
| [`ICost` 家族](Addon-Cost) | 定价、扣费、接一个 EMC 来源 |
| [版本与两端安全](Addon-Compat) | 五条兼容承诺、`VERSION` 怎么判、哪些能在服务端碰 |
| [浏览器后端](Addon-Browser-Backend) | `IBrowser` / `IBrowserBackend`，唯一一个不在 `api` 包里的扩展点 |
| [⚠ 非踩不可的坑](Addon-Pitfalls) | 上面几页里所有警告的集中版，写完代码对一遍 |

---

## 一张总表

「起于」指**在现在这个包名下**从哪一版开始有——包名也是 API，挪过包的类按挪完那一版算。

| 类型 | 干什么 | 怎么注册 | 哪一端 | 起于 | 详见 |
|---|---|---|---|---|---|
| `client.app.IPhoneApp` | 一个 App | SPI | **仅客户端** | 1.0.46 | [→](Addon-IPhoneApp) |
| `client.app.RequiredMod` | 前置 / 联动模组的声明 | 记录，直接 new | 仅客户端 | 1.0.46 | [→](Addon-IPhoneApp#requiredmod) |
| `client.ui.IPhonePage` | 画在手机屏幕**里**的一页 | `IPhoneApp.openPage()` 返回 | 仅客户端 | 1.2.13 | [→](Addon-IPhonePage) |
| `client.ui.PhoneCanvas` | 一帧的绘制上下文 | MCphone 传给你 | 仅客户端 | 1.2.13 | [→](Addon-IPhonePage#phonecanvas) |
| `client.ui.PhoneStyle` | 手机当前的配色 | `canvas.style()` | 仅客户端 | 1.2.13 | [→](Addon-IPhonePage#phonestyle) |
| `client.store.IAppSource` | 商店里的 App 从哪来 | SPI | 仅客户端 | 1.0.46 | [→](Addon-Store) |
| `client.store.AppInfo` | 商店列表里的一条 | `AppInfo.builder()` / `of()` | 仅客户端 | 1.2.12 | [→](Addon-Store#appinfo) |
| `cost.ICost` | 「要花点什么」 | 直接构造 | **两端** | 1.0.40 | [→](Addon-Cost) |
| `cost.ItemCost` / `cost.EmcCost` | ICost 的两个实现 | 直接构造 | 两端 | 1.0.40 | [→](Addon-Cost) |
| `cost.IAppPriceProvider` | 给 App 报价 | SPI | 两端 | 1.0.40 | [→](Addon-Cost#iapppriceprovider) |
| `cost.IEmcWallet` / `cost.EmcWallets` | 接一个 EMC 来源进来 | `EmcWallets.set()` | 两端 | 1.0.40 | [→](Addon-Cost#iemcwallet--emcwallets) |
| `MCphoneApi.VERSION` | API 代号 | 读常量 | 两端 | 1.2.12 | [→](Addon-Compat) |

## SPI 注册

三个接口走 SPI。服务文件放 `src/main/resources/META-INF/services/`，**文件名就是接口全名**，内容是你的实现类全名，一行一个：

```
com.november.mcphone.api.client.app.IPhoneApp
com.november.mcphone.api.client.store.IAppSource
com.november.mcphone.api.cost.IAppPriceProvider
```

> ⚠ 一个附属构造失败不会中断整个扫描（见 `util/SpiLoader`），但那个 App 就是没了，而且只在日志里留一行。
> 别指望它兜底 —— 见[坑 · SPI 构造失败是静默的](Addon-Pitfalls#spi-构造失败是静默的)。

## 有没有现成的例子

有：[november521/mcphone-deepseek](https://github.com/november521/mcphone-deepseek)，MCphone 的第一个附属，一个 DeepSeek 对话 App。

它用到了 `IPhoneApp` + `IPhonePage` + `PhoneCanvas` + `PhoneStyle`，纯客户端，独立仓库，可以整个抄结构。

已知的第三方附属都收在[附属一览](Addons)，收录规则也在那一页。

## 示例代码由编译器守着

本文档的全部示例代码另存一份于
[`layers/loader/neoforge/docs/AddonApiExamples.java`](https://github.com/november521/mcphone/blob/main/layers/loader/neoforge/docs/AddonApiExamples.java)，
可直接取用。它放在 NeoForge 加载器层，因其 `import` 的 `Tags` 为 NeoForge 专有。
该文件**只要求编译通过**，不要求运行：

```bash
CP="build/classes/java/main:build/moddev/artifacts/neoforge-<版本>-merged.jar:$(tr '\n' ':' < build/moddev/serverLegacyClasspath.txt)"
javac -cp "$CP" -d /tmp/doccheck layers/loader/neoforge/docs/AddonApiExamples.java
```

api 包中的方法名、参数顺序或返回类型一经改动，该文件立即编译失败，据此可知文档需同步更新。这一约束不依赖人工记忆。

---

[首页](Home) ｜ 下一页：[三分钟做一个 App](Addon-Quickstart)
