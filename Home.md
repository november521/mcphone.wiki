# MCphone

把一部能用的智能手机塞进 Minecraft —— 拍照、翻相册、换壁纸、听歌、聊天、装 App。

**Minecraft 1.21.1** · **NeoForge 21.1.200+** · 客户端与服务端都需安装

## 下载

[Modrinth](https://modrinth.com/mod/mcphone) ｜ [CurseForge](https://www.curseforge.com/minecraft/mc-mods/mcphone) ｜ [Releases](https://github.com/november521/mcphone/releases) ｜ [Issues](https://github.com/november521/mcphone/issues)

---

## 使用手册

| 页面 | 内容 |
|---|---|
| [使用手册总览](Manual) | 手册的分类索引与常见问题速查 |
| [快速开始](Getting-Started) | 可选依赖、工作台合成、开机与关机、主屏排列与翻页 |
| [📱 副手 HUD](Phone-Hud) | 手机挂在画面上：Alt 操作、G 叫出、摆位置与大小 |
| [内建 App 一览](Apps) | 十五个 App 一张表 |

### App

| 页面 | 内容 |
|---|---|
| [📷 拍照与相册](App-Photos) | 取景与快门闪光、缩略图网格、删除 |
| [🎵 音乐](App-Music) | 曲库与唱片仓、NetMusic、格式与 MP3 限制 |
| [🕐 时钟与天气](App-Clock-Weather) | 游戏内时间、六种天气与对应玩法 |
| [💬 美西螈（聊天）](App-Chat) | 好友、会话、发图与表情、GIF、传送到好友身边 |
| [📝 小工具](App-Tools) | 记事本 · 末影箱 · 传送石 |
| [🌐 浏览器](App-Browser) | 地址栏兼搜索、MCEF、已知限制 |
| [📖 阅读](App-Reader) | 书架与书城、搜索、三种书源 |
| [✅ 任务书](App-Quests) | FTB Quests 联动 |
| [🖥 终端](App-Terminal) | AE2 / RS / Tom's，终端卡槽 |
| [🏪 应用商店](App-Store) | 装卸 App、「联动App」页 |

### 自定义与开服

| 页面 | 内容 |
|---|---|
| [⚙️ 设置](Settings) | App 管理器、快捷键、壁纸、界面大小、字体颜色、设备名称 |
| [换肤（资源包）](Skinning) | 44 个贴图位、九宫格 `.mcmeta`、App 与天气图标 |
| [服主须知](Server-Admin) | 服务端配置、图片占多少硬盘、数据存在哪儿 |

---

## 附属

第三方基于 MCphone 的 App SPI 做的模组收在[附属一览](Addons)，其中也写了收录规则。
它们各自独立发布与维护，不是 MCphone 的一部分。

### 接口文档

给附属模组开发者：做一个手机 App、画在手机屏幕里、往应用商店里塞东西、给操作定个价。

| 页面 | 内容 |
|---|---|
| [附属接口文档](Addon-API) | 总览：一张总表、SPI 注册、示例仓库 |
| [三分钟做一个 App](Addon-Quickstart) | 依赖、四个方法、SPI 文件、语言与贴图 |
| [`IPhoneApp`](Addon-IPhoneApp) | 一个 App 的全部方法：签名、默认值、调用时机 |
| [`IPhonePage` / `PhoneCanvas` / `PhoneStyle`](Addon-IPhonePage) | 把界面画在手机屏幕内部 |
| [`IAppSource` / `AppInfo`](Addon-Store) | 自定义应用商店来源 |
| [`ICost` 家族](Addon-Cost) | 定价、扣费、EMC 来源 |
| [版本与两端安全](Addon-Compat) | 五条兼容承诺、`VERSION`、哪些能在服务端碰 |
| [浏览器后端](Addon-Browser-Backend) | `IBrowser` / `IBrowserBackend` |
| [⚠ 非踩不可的坑](Addon-Pitfalls) | 所有警告的集中版 |

---

## 支持的版本

当前发布的构建仅有 **Minecraft 1.21.1 · NeoForge** 一项，本 wiki 的截图与操作说明
均以其为准。其余 Minecraft 版本与加载器（Forge、Fabric）尚无可供下载的构建。

仓库不按 Minecraft 版本或加载器分支，全部目标位于 `main`。发版时逐个目标构建，
所有 jar 挂载于同一个 Release，文件名形如 `mcphone-<版本>-<目标>.jar`。

计划支持的目标及各自状态见
[`versions/targets.json`](https://github.com/november521/mcphone/blob/main/versions/targets.json)。

[从源码构建](Development) ｜ [MIT 许可](https://github.com/november521/mcphone/blob/main/LICENSE)
