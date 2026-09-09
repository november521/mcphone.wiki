# 快速开始

[首页](Home) ｜ [使用手册](Manual) ｜ 下一页：[📱 副手 HUD](Phone-Hud)

装什么、怎么合成、怎么开机、主屏怎么摆。

**Minecraft 1.21.1** · **NeoForge 21.1.200+** · 客户端与服务端都需安装

---

## 可选依赖

MCphone **自身没有任何前置**。缺了谁都照常开机，只是少那一个 App。

| 模组 | 装了会怎样 |
| --- | --- |
| [Curios](https://modrinth.com/mod/curios) | 手机多一个饰品栏槽位，可以挂在腰上 |
| [Waystones](https://modrinth.com/mod/waystones) | 多一个[「传送石」App](App-Tools#-传送石) |
| [MCEF](https://modrinth.com/mod/mcef) | 多一个[「浏览器」App](App-Browser) |
| [NetMusic](https://modrinth.com/mod/net-music) | 它刻录的 CD 能放进[唱片仓](App-Music#唱片仓与-netmusic)，走到哪儿放到哪儿 |
| [Patchouli](https://modrinth.com/mod/patchouli) | 多一个[「阅读」App](App-Reader)，整合包里所有教程手册收进一个书城 |
| [GuideME](https://modrinth.com/mod/guideme) | 书城里多出用它做手册的模组那几本（**AE2**、**现代化工艺**都硬依赖它），[自动发现](App-Reader#guideme一次全收)，不用逐个适配 |
| [Immersive Engineering](https://modrinth.com/mod/immersiveengineering) | 书城里多一本《工程师手册》——那本书自成一套，靠[白名单](App-Reader#白名单非-patchouli-的手册)单独适配 |
| [FTB Quests](https://www.curseforge.com/minecraft/mc-mods/ftb-quests-forge) | 多一个[「任务书」App](App-Quests) |
| [AE2](https://modrinth.com/mod/ae2) · [Refined Storage](https://modrinth.com/mod/refined-storage) · [Tom's Simple Storage](https://modrinth.com/mod/toms-storage) | 多一个[「终端」App](App-Terminal)。**三家有一家就够** |
| [Integrated Dynamics](https://modrinth.com/mod/integrated-dynamics) | **不**多任何功能，只让崩溃报告[指认对人](Server-Admin#装了-integrated-dynamics-的话) |

> 未安装对应模组时，依赖它的 App 不出现在主屏和应用商店的普通列表中——商店里放一个点了必然报错的东西，比它不存在更糟。
> 缺了什么则由商店的[「联动App」页](App-Store#联动-app-页)回答。

---

## 怎么拿到手机

工作台合成，一次一部：

```
玻璃   玻璃   玻璃
红染料 黄染料 蓝染料
铁锭   红石   铁锭
```

### 开机与关机

| 操作 | 结果 |
|---|---|
| 手持右键 | 开机 |
| 按 **H** | 手机在背包或饰品槽里也能开机，不必先切到手上 |
| 按 `Esc` ／ 点机身外面 | 关机 |
| 屏幕底部导航栏 ◁ | 退回上一层 |

`Esc` **不分层级**：开到哪一页按下去都是直接关机；要退一层走 ◁。

### 按键一览

模组注册的五个键，均可在原版「选项 → 按键设置 → **MCphone**」中改：

| 键 | 默认 | 作用 |
|---|---|---|
| `key.mcphone.open_phone` | **H** | 开机 |
| `key.mcphone.camera_shutter` | **V** | [相机](App-Photos)：拍照 |
| `key.mcphone.camera_exit` | **X** | 相机：退出 |
| `key.mcphone.hud_toggle` | **G** | 唤出 / 收起[副手 HUD](Phone-Hud) |
| `key.mcphone.hud_interact` | **左 Alt** | 唤出 / 收起 HUD 上那部手机的鼠标操作 |

五个默认键在 Minecraft 1.21.1 原版中均未被占用。

此外每个 App 还能各绑一个自己的快捷键，见[每个 App 一个快捷键](Settings#每个-app-一个快捷键)。

---

## 主屏

### 拖动排序

按住图标直接拖动即可换位，其余图标实时让位，松手落定。

| 项 | 值 |
|---|---|
| 起拖阈值 | 移动 **3 像素**才算拖动，轻点仍是打开 App |
| 移动方式 | **插入**，不是对调——把第一个拖到第三格，中间那些依次前移 |
| 顺序存放 | 客户端 `config/mcphone/installed/<存档>.json`，按存档记 |
| 新装的 App | 落在最后一格，不打乱已有排列 |

### 分页

| 项 | 值 |
|---|---|
| 每行 | **4** 个 |
| 每页行数 | **最多 5 行**（上限；实际行数按屏幕剩余高度计算） |
| 页码点 | 直径 3 像素，间距 4；**只有一页时不绘制** |

> 只有一页时画一个孤零零的点，会让人以为还能往旁边划。

翻页三种方式：

| 方式 | 参数 |
|---|---|
| 滚轮 | — |
| 在空白处横向滑动 | 位移超过 **24 像素**触发 |
| 点击页码点 | 直接跳转 |

翻页动画 160 毫秒。

### 把 App 挪到别的页

拖着图标**停在屏幕左右边缘**：边条（宽 10 像素）由浅到深亮起，停满 **0.4 秒**自动翻页，手不必松开。

> 不是「碰到就翻」：拖向最右一列的路上必然扫过右边条，一碰就翻的话最后一格永远放不进去。

---

[首页](Home) ｜ [使用手册](Manual) ｜ 下一页：[📱 副手 HUD](Phone-Hud)
