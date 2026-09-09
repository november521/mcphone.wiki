# 从源码构建

[首页](Home) ｜ [使用手册](Manual)

仓库结构、构建命令、版本号规矩、映射与许可。

## 一个分支，多个版本

这个仓库**不按 Minecraft 版本或加载器分分支**。所有目标都在 `main` 上，一次发版
所有目标各出一个 jar，挂在同一个 Release 上。

按 Minecraft 版本或加载器分支时，非主力分支的更新依赖额外的「追平」提交，其时机
不受任何机制约束，老版本因而长期滞后。全部目标置于同一分支后，某一目标未跟上
**在构建中直接暴露**。

支持哪些目标写在 [`versions/targets.json`](https://github.com/november521/mcphone/blob/main/versions/targets.json)：

| 目标 | Minecraft | 加载器 | 状态 |
|---|---|---|---|
| `1.20.1-forge` | 1.20.1 | Forge | 代码在 `1.20.1-forge` 分支上，尚未并入 |
| `1.20.1-neoforge` | 1.20.1 | NeoForge | 尚未开始 |
| `1.20.1-fabric` | 1.20.1 | Fabric | 尚未开始 |
| `1.21.1-forge` | 1.21.1 | Forge | 尚未开始 |
| `1.21.1-neoforge` | 1.21.1 | NeoForge | **可构建** |
| `1.21.1-fabric` | 1.21.1 | Fabric | 社区 PR 已有可跑实现，尚未并入 |

**矩阵是规则，不是清单。** 每个 Minecraft 版本必须有 Forge / NeoForge / Fabric
三个条目，新增一个 Minecraft 版本即新增三条。缺失的目标同样要落在 `targets.json` 里
（`buildable: false`，`note` 写明卡在何处）—— 未声明的缺失不可见。CI 的
`guard-version` 校验这一条。

尚未构建成功的目标，`java` / `gradle` / `loader_version` 填的是推断值，与实测值在形式上
无从区分。推断的字段名列在该条目的 `unverified` 数组里。`buildable` 置为 `true` 时
必须清空 `unverified` —— 构建成功即意味着这些值已被验证，CI 拒绝两者并存。

## 目录

```
shared/               与 Minecraft 版本、加载器都无关的代码与资源
versions/<层名>/      挂了该层的目标共用（与加载器无关、但只在某些版本成立的代码）
versions/layers.json  有哪些共享层，一处声明
platforms/<目标名>/   各目标自己的工程（含它自己的 gradle wrapper）
gradle/               各平台共用的构建校验
versions/targets.json 支持哪些目标，一处声明
docs/                 带 main() 的断言测试与发版说明
```

代码**分块共用**，共三层：

| 目录 | 谁用 | 允许什么 |
|---|---|---|
| `shared/` | 全部目标 | 与 Minecraft 版本、加载器都无关的代码 |
| `versions/<层名>/` | 挂了该层的目标 | 与加载器无关、但只在某些 Minecraft 版本上成立的代码 |
| `platforms/<目标名>/` | 单个目标 | 目标专有的一切 |

中间那层的存在理由：手写编解码与各类网络包只受 Minecraft 版本约束，与加载器无关。
若无此层，同一 Minecraft 版本的三个加载器目标将各持一份副本，而无任何机制要求三份
一致 —— 即按分支划分的同一问题缩小到目录之间，且失去「构建中直接暴露」这一性质。

层名为「该套 API **自哪个 Minecraft 版本起**存在」，而非某一具体版本：1.21.1 与后续
更高版本同挂 `1.20.5+`，因其内容相同。

**层由配置文件声明**，构建脚本不写死：`versions/layers.json` 定义有哪些层，
`versions/targets.json` 中每个目标的 `layers` 字段声明它挂哪几层。新增目标或新增层
只改 JSON，`build.gradle` 无须改动。

### 什么该进 `shared/`

判据只有一条：**每个目标都能原样编译通过**。矩阵中 Minecraft 最低一档为 1.20.1，
加载器有三种，因此 `shared/` 中不得出现仅在单一目标上成立的构造。
`./gradlew build` 中的 `verifySharedIsTargetNeutral` 校验四条：

| 判据 | 形态 |
|---|---|
| 加载器导入 | `net.neoforged` / `net.minecraftforge` / `net.fabricmc` / `cpw.mods` |
| 1.20.5+ 原版类型 | `StreamCodec`、`ByteBufCodecs`、`CustomPacketPayload`、`DataComponent*` |
| 注入到原版类型上的方法 | `player.getData(...)`（NeoForge）、`getCapability(...)`（Forge） |
| `ItemStack` 的组件读写 | `stack.get(ModDataComponents...)`，1.20.5 起才有 |

第三、四条**不以 `import` 出现**：它们是加载器或高版本原版注入到原版类型上的方法，
仅检查导入语句无法发现。

这四条是替身判据。真判据为「以 1.20.1 的类路径编译 `shared/`」，须待 1.20.1 目标并入
之后才具备。在此之前该条边界无其他守卫。

`shared/` 里的代码会引用一批**只定义在 `platforms/` 下**的类型。它们分两类，写新平台
之前先读 [`shared/PLATFORM-SEAMS.md`](https://github.com/november521/mcphone/blob/main/shared/PLATFORM-SEAMS.md)：

| 类别 | 处理方式 |
|---|---|
| **有意的接缝** | 每个平台各实现一份，全限定名与签名相同，方法体各异 |
| **尚未迁移** | 不得重新实现，后续将并入 `shared/` |

前者的典型是 `PhonePlayerData`：NeoForge 侧以 Data Attachment 存储，1.20.1 仅能退回
裸 NBT；其对应者 `PhoneItemData` 在本目标上使用数据组件，该机制 1.20.5 起才有。

清单中的两段由构建生成：`./gradlew updateSeamsDoc` 重写，`verifySeamsDocCurrent`
校验其与源码一致。分类判据与上述闸**共用同一份定义**，二者的结论不会分歧。

将归入「有意的接缝」的类型移入 `shared/` 会被单独拦下，`updateSeamsDoc` 同样拒绝执行 ——
若允许重写文档，该次误移将被文档追认，构建随之转绿。

> **拆分尚未完成。** 平台目录中仍有大量应当共用的代码。边界须待第二个目标并入后
> 才能确定：上述判据可挡下一部分，但对「方法名不变、签名变更」一类无效，
> 该类差异只有以另一版本实际编译才能发现。

## 构建

构建在目标自身的工程目录下执行，**不在仓库根** —— 仓库根不含 `gradlew`。

```bash
cd platforms/1.21.1-neoforge
./gradlew build      # 产物在 platforms/1.21.1-neoforge/build/libs/
./gradlew runClient  # 开发环境启动
```

各目标的 Gradle 与 Java 版本**允许不同**，由 `targets.json` 的 `gradle` 与 `java`
字段记录。各目标独立构建，CI 逐个执行，无须合并为单一构建。

`./gradlew build` 附带执行七项校验，定义于 `gradle/mcphone-checks.gradle`，各平台共用一份：

| 校验 | 内容 |
|---|---|
| `verifyServiceFiles` | `META-INF/services` 中声明的类均实际存在（该文件为纯文本，编译器不作检查） |
| `verifyDistIsolation` | 服务端类未引用客户端类型 |
| `verifyJava17Compatible` | 以 `--release 17` 重新编译一遍：1.20.1 目标运行于 Java 17 |
| `verifySharedIsTargetNeutral` | `shared/` 中无仅在单一目标上成立的构造 |
| `verifyLayer<层名>` | 该共享层中无绑定单一加载器的构造，且数据包目录名与该层的 `since` 相符（每挂一层注册一道） |
| `verifySeamsDocCurrent` | 接缝清单与源码一致 |
| `assertTests` | 执行 `docs/` 下全部带 `main()` 的断言测试 |

## 版本号：不要手改

`mod_version` 与模组身份信息（`mod_id` / `mod_name` / `mod_license` / `mod_group_id`）
仅存于**仓库根的 `gradle.properties`**，各平台不得重复定义。全部目标共用同一版本号：
同一版本号在不同目标上必须对应同一次改动。

**该字段只由发版流程修改**：Actions → Release → Run workflow，选择 patch / minor / major，
CI 计算新版本号、写入文件、以 `github-actions[bot]` 身份提交并打 tag，随后逐个目标构建，
将全部 jar 挂载于同一个 Release。

手动修改由 CI 的 `guard-version` 拦截，其判据为提交人身份：仅 bot 可改。

发版说明写入 `docs/release-notes/next.md` —— 版本号由 CI 在发版时计算，撰写时无从得知。
发版流程将该文件更名为 `v<新版本>.md` 一并提交。

## 加一个新目标

1. 在 `platforms/` 下建立目录，放置该目标自身的 Gradle 工程与 wrapper；
2. 在其 `build.gradle` 中接入 `shared/`，并 `apply from` 共用校验；
3. 在 `versions/targets.json` 中新增一条，填写 `minecraft` / `loader` / `java` /
   `gradle` / `project` / `layers`，`buildable` 置 `false`，推断的字段列入 `unverified`；
4. 构建成功后将 `buildable` 置 `true` 并清空 `unverified` —— 自此该目标计入每次发版。

`buildable: false` 的目标可以先行声明而尚不能构建，不影响发版。

## 映射

Mojang 官方名 + Parchment，其许可见
<https://github.com/NeoForged/NeoForm/blob/main/Mojang.md>。

---

## 许可

[MIT](https://github.com/november521/mcphone/blob/main/LICENSE)。

仓库根目录的 `TEMPLATE_LICENSE.txt` 另属一事：该文件为 NeoForged 对 MDK 模板文件的 MIT 声明，按其署名要求保留，与本模组自身的许可无关。

---

[首页](Home) ｜ [使用手册](Manual) ｜ 上一页：[服主须知](Server-Admin)
