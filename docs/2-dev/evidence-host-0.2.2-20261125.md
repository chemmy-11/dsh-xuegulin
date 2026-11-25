# 证据归档 · 宿主 dsh 0.2.2-rc.5 适配（2026-11-25）

> 按 [CONTRIBUTING.md](../../CONTRIBUTING.md)「宿主版本适配」五步执行（依赖面 → 契约面 → 门禁 → profile 实测 → 记录）。
> 本档只记录**这次真的跑了什么、看到了什么**；结论与判据留在正文，推测一律标为推测。

## 0. 环境四元组

| 项 | 值 |
|---|---|
| dsh 版本 | **0.2.2-rc.5**（`dsh --version` 与 `app.asar` 内 `@deepseek-ai/dsh/package.json` 双读一致；Electron 44.7.0） |
| profile 名 | `probe`（**隔离 home**：`%TEMP%\dsh-nautilus-probe`，独立于 `~/.dsh`；不是 `desktop`） |
| 装配方式 | `dsh plugin --profile probe add link:D:\dsh-nautilus`（pnpm 11.28.5，**bundle 层**，非 patch 热装配） |
| 结果 | 六件套全绿 + 活体验证 6/6 断言通过 + 浏览器内面板可视 |

同版本宿主侧的 in-box 组件（按 `package.json` 读取，非推断）：

| 包 | 宿主实装 |
|---|---|
| `@deepseek-ai/cordis` | 4.1.0 |
| `@deepseek-ai/schemastery` | 3.19.0 |
| `@deepseek-ai/dsh-host-webserver` | 0.2.2-rc.5 |
| `@deepseek-ai/dsh-client-ui-renderer` / `-layout` / `-sidebar` | 均 0.2.2-rc.5 |
| `@deepseek-ai/dsh-client-runtime` | **不存在**（0.1.5 起移除，与本仓库既有记载一致） |
| `@deepseek-ai/dsh-client-ui-slots` | **不存在**（0.2.2 线上已无此包；slots 服务由 `dsh-client-ui-renderer` 提供） |

## 1. 触发与改动表

触发：桌面宿主前进到 `0.2.2-rc.5`，而本包 peer 只覆盖到 `^0.2.0-rc.1` —— 这正是
[nal7 复盘](./nautilus-al7-postmortem.md) 里「兼容门整包拒装」的同族形态，必须先补范围再谈别的。

| # | 改动 | 位置 | 判据 |
|---|---|---|---|
| 1 | devDep pin `0.2.0-rc.1` → `0.2.2-rc.5` | `package.json` | 构建对准真实宿主（R3 要求 peer 覆盖此 pin） |
| 2 | peer 追加 `^0.2.2-rc.5`（**保留全部旧分支**） | `package.json` | 旧宿主仍可装；新分支自带预发布标签（R4） |
| 3 | 客户端构建白名单剔除两处死包名（`@deepseek-ai/dsh-client-ui-slots`、非 scoped `cordis`） | `scripts/build-client.mjs` | 名字已解析不到；**成品字节不变**（下 §2.3 实测） |
| 4 | 兼容性节与 401 排障条更新到 0.2.2 口径 | `README.md` / `README.en.md` | 不得留下「当前宿主 = 0.2.0-rc.1」的失实声明 |
| 5 | 红线 1 的 peer 范围串补齐（原串还停在 `^0.1.7-rc.1`） | `CONTRIBUTING.md` | 文档与 `package.json` 必须同源 |

**没有业务代码改动。** 契约面逐项核对后未发现变化，按「契约没变就不改码」处理。

## 2. 契约面逐项核对

### 2.1 宿主侧

| 契约 | 本包用法 | 0.2.2-rc.5 结论 |
|---|---|---|
| `session/event` 信封 `{type, seq, time, data}` | `src/index.ts` 订阅，`src/nexus/turns.ts` duck-type 解析 | 未变（`typecheck` 无错，活体迁移与采集启动正常） |
| `ctx.webServer.register(WebRoute{kind,path,handler})` | `src/routes.ts` 8 条 + `src/pulse/routes.ts` 若干 | 未变（`kind:'exact'` / `'prefix'` 两型均被类型接受，运行期路由全部命中） |
| `ctx.tools.register(ToolDefinition{…, output:{schema,render}})` | `src/nexus/selfcheck.ts` 手写 duck-type | 未变（`test-tool-surface.mjs` 复刻的 0.2.0 硬校验全部通过，含 `output.render` 必填、schema 可 JSON 往返、非保留名 `run_code`） |
| `ctx.effect` / `ctx.on` / `ctx.plugin(子插件)` | 全包 | 未变 |

### 2.2 客户端侧

| 契约 | 本包用法 | 0.2.2-rc.5 结论 |
|---|---|---|
| `Context` 来自 `@deepseek-ai/cordis` | `src/client/*` | 未变 |
| `ctx.slots`（`slots.inject(key)` + `slots.register(def, Component)`） | `sidebar.panellist`（list 槽，用 `id`）+ `main`（keyed 槽，用 `key`） | 未变；两个槽名在 `dsh-client-ui-sidebar` / `-layout` 的产物里仍可检索到 |
| `ctx.layout.selectPanel(null)` | 工作台「返回会话」 | 未变（`selectPanel` 仍在 `dsh-client-ui-layout` 产物内） |
| `window.__ModuleLoader__.load({id, factory})` lazy-CJS 产物 | `scripts/build-client.mjs` | **未变**——这是本轮最担心的一条，实测面板正常挂载即为反证 |

### 2.3 构建白名单清理是**零行为改动**（实测）

| 时点 | `lib/client.js` SHA256 |
|---|---|
| 改 `build-client.mjs` 前 | `FF9C10E7E90DBEEAB264D9714CBBC7E2B455BC231EED038E3599396EFB22FF98` |
| 改后重建 | `FF9C10E7E90DBEEAB264D9714CBBC7E2B455BC231EED038E3599396EFB22FF98` |

`lib/index.js` 同为 `C8757052D473E2FD60CDE1D76C6F483FEFABCFDB12F9EF9C5C4759A2F7B428F4` 不变。
结论：那两处名字**从未被真正 import**，删的是悬空配置项，不是行为。若日后有人真去 import 它们，现在的白名单会挡在构建期而不是留到运行期炸。

## 3. 门禁（六件套 + 活体）

| 门 | 命令 | 结果 |
|---|---|---|
| 类型 | `npm run typecheck` | 通过（无输出即无错） |
| 构建 | `npm run build` | 通过（tsc + esbuild，`lib/client.js` 190 258 B） |
| 回归 | `npm test` | **tests 115 / pass 115 / fail 0** |
| 依赖合规 | `npm run check:deps` | OK（单实例合约 + 预发布分支 + peer/devDep 同步） |
| 导出形态 | `npm run check:exports` | OK（命名空间插件无 default 混用） |
| 元数据 | `npm run check:meta` | OK（单 Loader 条目 + 双半区 + `files` 清单） |

### 3.1 宿主兼容门（本轮的关键护栏）

```
[host-compat] 已解析宿主运行时来源：0.2.2-rc.5 ← devDep pin @deepseek-ai/dsh-host-webserver |
                                       0.2.2-rc.5 ← desktop asar D:/dsh/resources/app.asar
✔ 宿主兼容门：本包 peer 范围覆盖测试机上每个可解析的宿主运行时（includePrerelease 语义同宿主）
✔ 宿主兼容门：负向对照——事故时的旧范围必须判不兼容（证明本门具备失败能力）
✔ 宿主兼容门：宿主 peer 的每个 || 分支都带预发布标签
```

门同时读到了**两条独立来源**（devDep pin 与桌面 asar），且都判为 `0.2.2-rc.5`——即「构建对准的宿主」与「真实运行的宿主」这次是同一条线，
不存在 nal7 复盘里「devDep 停在旧版、于是门根本不知道新版存在」的盲区。

### 3.2 活体验证（`scripts/check-host-live.mjs`，目标 `http://127.0.0.1:3099`）

启动日志（节选，证明组合面而非仅 HTTP 可达）：

```
[nautilus] 数据目录 C:\Users\...\Temp\dsh-nautilus-probe\nautilus
[nautilus] Pulse OS/GPU 层已挂载（子插件）
[nautilus] 会话读数采集启动（官方 session/event 直采）
[nautilus] M3-F 就绪（自评工具 / B 方案原文 / 白盒分析）
[pulse] 告警就绪：规则 4/5 启用
```

断言结果（`EXIT=0`）：

| 组 | 断言 | 实测 |
|---|---|---|
| 组合面 | `/api/nautilus/m2/state` · `/m2/alignments` · `/m2/sessions` | 三条全 **200 + 本插件 JSON 信封**（带 `revision`），不是兜底 200 |
| 兜底对照 | `/api/nautilus/nope` · `/api/pet/nope` | 均 401 裸文本 `unauthorized`（**仅记录**，不作判据——兜底与插件无关） |
| 客户端组合 | index 注入 + 模块图 | 含 `@dsh-external/dsh-nautilus` 标识，含 `nautilus/client.js&rev=<hash>` |
| 采集活性 | `metric_sample.max(ts)` 前移 | `1795618351117 → 1795618361388`，行数 `94 → 114`（pulse 子插件在写） |

`turn_read` 在窗口内 `0 → 0`：探针实例没有跑 agent 轮次，**逐轮采集无法在此环境验证**（如实记为未观测，不作失败判据）。

### 3.3 浏览器内的客户端半区（postmortem 0003 红线）

在 probe 实例的真实页面上（不是只看 HTTP 200）：

- 侧栏「全局面板」出现了 **Nautilus 工作台** 条目，图标是本包自绘 SVG；
- 点进去后主区渲染出完整工作台：`NEXUS 在场 / PULSE 在场 / 告警 0`、`采集器心跳 22:53:36`（tick 22）、
  `窗口缓存命中率`、`延迟 TTFT`、`空间对齐度`、`自评覆盖 (AL-V1)` 五张 KPI 卡，以及 FIG.01 的四张 pulse 曲线
  （CPU 8.2% · 内存 15.1 GB · GPU 0% · 宿主进程 RSS 207 MB，均带实时时间戳）；
- **浏览器控制台零条目**（无 error / warn）：客户端插件在 0.2.2-rc.5 的加载器下干净挂载。

## 4. 诚实边界

1. **桌面应用内未复验**：本轮活体验证跑在**同版本 CLI + `web` 模板 profile + 隔离 home**（端口 3099）。
   桌面宿主（`dsh-desktop`，profile `desktop`）载荷的是同一个 `0.2.2-rc.5`，但桌面形态的两条已知差异
   （`dsh-app://app` 页面源、`/api/*` 主进程代理）本轮**没有重新实测**。要打消这条残余风险，需把插件装进 `desktop` profile
   并重启应用后复跑 `check-host-live`——那是打断当前会话的操作，留待显式授权。
2. **逐轮采集/自评工具未跑真实轮次**：`turn_read` 全程为空；工具面只做了注册形状与调用签名的契约回归（115 项内的 5 条用例），
   没有在真实 agent 轮次里观测落库。
3. **pulse 只验了「在写」**：`metric_sample` 前移与四张曲线可见即全部证据；告警规则/证据冻结/LLM 报告这条链本轮未触发。
4. **结论的适用范围**：本次改动只覆盖 `0.2.2-rc.5` 与「未变的契约面」。`0.2.3-alpha.*` 已在 npm 上，若面向它推进，
   应把本档 §2 的逐项核对照样重跑一遍，而不是沿用本结论。
