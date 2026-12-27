# BlueMap — LMili 适配版

- 原仓：https://github.com/BlueMap-Minecraft/BlueMap （克隆时 HEAD `9c77253`，2026-12-23；上游最新 tag `v5.31`，本版版本固定为 `5.31-lmili.1`）
- 协议：MIT，保留原仓 `LICENSE` 与署名。
- `api/` 原为 BlueMapAPI 子模块（`96db23b`），已将源码随仓 vendored，删除 `.gitmodules` 与子模块 `.git`，CI 无需再拉子模块。

## 调度适配（上游 Folia 优先）

上游 Paper 实现本身已声明 `folia-supported: true`，玩家位置更新走实体调度
（`Player#getScheduler().runAtFixedRate`），世界保存的主线程路径由
`FoliaSupport.IS_FOLIA` 守卫、Folia 上跳过。本次保留上游 Folia 路径，
仅在 `FoliaSupport` 增加 LMili 检测（反射 `fun.bm.mili.api.Mili.isSupported()`，
无编译期依赖），使 LMili 上必然进入 folia-support 模式、不走
`Bukkit.getScheduler().getMainThreadExecutor()` 主线程保存路径。
未引入 lmili-api 适配层（上游 Folia 路径已覆盖）。

## 改动清单

- 新增 `implementations/paper/src/main/resources/lmili.json`：id `lmili.bluemap`，
  通用插件声明真实主类 `de.bluecolored.bluemap.bukkit.BukkitPlugin`，随 shadowJar 进 jar 根目录。
- `plugin.yml`：新增 `mili-supported: true`（`folia-supported: true` 上游已有）。
- `buildSrc/.../versioning.kt`：`gitVersion()` 固定返回 `5.31-lmili.1`。
  上游靠 git tag/历史推导版本，浅克隆或删 `.git` 后会得到 `0.0-dirty`。
- 新增 `.github/workflows/build-release.yml`：push(main)+workflow_dispatch，
  JDK 25，`bash gradlew :paper:shadowJar -x test`，softprops 发 jar。
  注意产物名是上游 shadow 命名 `paper-<version>-shadow.jar`
  （`implementations/paper/build/libs/`），非 manifest 预估的 `bluemap-*-paper.jar`
  （那是上游 `release` 任务的改名产物，依赖 spotlessCheck，本 CI 不走）。

## 已知限制（未改，如实记录）

- 渲染与 Web 仍是上游自建线程池，未替换为 LMili 统一调度：
  `core` 的 `BlueMap.THREAD_POOL`（ForkJoinPool 渲染池）与
  `BlueMap.SCHEDULER`（单线程 ScheduledExecutorService）、
  内嵌 HTTP 服务的 virtual-thread-per-task executor
  （`common/web/http/HttpServer`）、metrics/日志的自建线程。
  这是上游架构（离线渲染 + 内嵌 Web 服务），本次不改，只如实声明；
  它们不直接触碰 Bukkit 世界状态，区块/玩家读取走上游 Folia 安全路径。
- 构建含前端 webapp（node-gradle 下载 Node 并 `npm ci` 构建），
  本地与 CI 均需网络。
- 未做 LMili 实机运行验证。
