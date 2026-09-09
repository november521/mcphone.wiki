# 从源码构建

[首页](Home) ｜ [使用手册](Manual)

仓库结构、构建命令、版本号规矩、映射与许可。

## 一个分支，多个版本

这个仓库**不按 Minecraft 版本或加载器分分支**。所有目标都在 `main` 上，一次发版
所有目标各出一个 jar，挂在同一个 Release 上。

按版本分分支的毛病是老版本永远慢半拍：功能落在主力分支上，再靠一轮轮「追平」补过去，
而那一轮什么时候来没人保证。同一个分支之后，某个目标没跟上是**当场可见的**。

支持哪些目标写在 [`versions/targets.json`](https://github.com/november521/mcphone/blob/main/versions/targets.json)：

| 目标 | Minecraft | 加载器 | 状态 |
|---|---|---|---|
| `1.21.1-neoforge` | 1.21.1 | NeoForge | 可构建 |
| `1.20.1-forge` | 1.20.1 | Forge | 工程尚未并入 |
| `1.21.1-fabric` | 1.21.1 | Fabric | 尚未开始 |

## 目录

```
shared/               与 Minecraft 版本、加载器都无关的代码与资源
platforms/<目标名>/   各目标自己的工程（含它自己的 gradle wrapper）
gradle/               各平台共用的构建校验
versions/targets.json 支持哪些目标，一处声明
docs/                 带 main() 的断言测试与发版说明
```

代码是**分块共用**的：能共用的写在 `shared/`，各目标自己的写在 `platforms/<目标名>/`。
平台的 `build.gradle` 用一行 `sourceSets.main.java.srcDir '../../shared/src/main/java'`
把共享部分接进来。

> **拆分尚未完成。** `shared/` 眼下只放了已有断言测试兜底的那批纯逻辑类，平台目录里
> 还有大量本该共用的代码 —— 包括 `api` 包的一部分。边界要等第二个目标并进来才看得准。

## 构建

**在目标自己的工程目录下跑，不是仓库根** —— 仓库根没有 `gradlew`。

```bash
cd platforms/1.21.1-neoforge
./gradlew build      # 产物在 platforms/1.21.1-neoforge/build/libs/
./gradlew runClient  # 开发环境启动
```

各目标的 Gradle 与 Java 版本**可以不同**（`targets.json` 的 `gradle` 与 `java` 字段就是
记这件事的），它们各建各的，由 CI 逐个跑，不必凑成一个构建。

`./gradlew build` 会连带跑几道校验：SPI 服务文件、dist 隔离、Java 17 兼容、断言测试。
它们写在 `gradle/mcphone-checks.gradle` 里，各平台共用一份。

## 版本号：不要手改

`mod_version` 与模组的身份信息（`mod_id` / `mod_name` / `mod_license` / `mod_group_id`）
只在**仓库根的 `gradle.properties`** 里有一份，平台里不许再定义 —— 所有目标必须是同一个
版本号，玩家在两个版本上装到的 v1.11.0 得是同一次改动。

**这一行只由发版流程改**：Actions → Release → Run workflow，选 patch / minor / major，
CI 算出新号、写进文件、以 `github-actions[bot]` 的身份提交并打 tag，然后逐个目标构建、
把全部 jar 挂上同一个 Release。

手改会被 CI 的 `guard-version` 拦下 —— 它认的是提交人身份：bot 改得，人改不得。

发版说明平时写进 `docs/release-notes/next.md`（版本号是 CI 现算的，写的时候你并不知道
自己写的是哪一版），发版时会被改名成 `v<新版本>.md` 一并提交。

## 加一个新目标

1. 在 `platforms/` 下建目录，放它自己的 Gradle 工程与 wrapper；
2. `build.gradle` 里接上 `shared/`，并 `apply from` 那份共用校验；
3. 往 `versions/targets.json` 加一条，填 `minecraft` / `loader` / `java` / `gradle` /
   `project`，`buildable` 先写 `false`；
4. 建得起来了再翻成 `true` —— CI 从那一刻起把它算进每次发版。

`buildable: false` 的目标可以先声明、还不能建，不影响发版。

## 映射

Mojang 官方名 + Parchment，其许可见
<https://github.com/NeoForged/NeoForm/blob/main/Mojang.md>。

---

## 许可

[MIT](https://github.com/november521/mcphone/blob/main/LICENSE)。

仓库根目录的 `TEMPLATE_LICENSE.txt` 是另一回事：那是 NeoForged 给 MDK 模板文件的 MIT 声明，按其署名要求保留，与本模组自身的许可无关。

---

[首页](Home) ｜ [使用手册](Manual) ｜ 上一页：[服主须知](Server-Admin)
