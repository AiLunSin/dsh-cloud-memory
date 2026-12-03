# dsh-cloud-memory · 云端记忆

[![ci](https://github.com/AiLunSin/dsh-cloud-memory/actions/workflows/ci.yml/badge.svg)](https://github.com/AiLunSin/dsh-cloud-memory/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/dsh-cloud-memory?label=npm)](https://www.npmjs.com/package/dsh-cloud-memory)
[![dsh](https://img.shields.io/badge/dsh-0.2.x-4f46e5.svg)](./dsh-memory/package.json)
[![node](https://img.shields.io/badge/node-%3E%3D22-339933.svg)](./dsh-memory/package.json)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

> **给 DeepSeek Harness 的跨会话记忆：语义 + 关键字双通道召回，三层缓存，一个能自己管的 Web 页面。**
>
> *Persistent cross-session memory for DeepSeek Harness: hybrid semantic + BM25 recall, RRF fusion, three-tier cache, and a Web management page.*

**现状**：`dsh-cloud-memory@1.0.1`，已发布 npm（`npm i dsh-cloud-memory`）。7 组离线测试通过；接真实 BGE-M3 端点后语义单路 top1 100%、混合 top3 100%；检索未命中约 46ms，缓存命中 <1ms。

新会话不必再交代一遍项目背景，这是它存在的唯一理由。

<img src="dsh-memory/docs/screenshots/01-memory-panel.jpg" width="820" alt="记忆面板：搜索、保存、编辑与删除">

| 混合检索 | 缓存与状态 |
| --- | --- |
| ![混合检索](dsh-memory/docs/screenshots/02-search-results.jpg) | ![缓存与状态](dsh-memory/docs/screenshots/03-cache-status.jpg) |

## 它解决什么

DSH 的会话是隔离的：昨天的架构决定、上周定下的命名约定、你反复强调的偏好，换个会话就没了。把上下文全塞进系统提示词，代价是每一轮都付 token。

Cloud memory 把它变成一次检索：

- **写入**：Agent 调 `memory_write` 保存稳定事实/偏好/决策，或你在面板里手动存。写入链路自带脱敏、去重、关键字抽取与向量化。
- **召回**：回答前调 `memory_search`，语义（BGE-M3 1024 维）+ 关键字（BM25，`Intl.Segmenter('zh')` 分词）双路并行，加权 RRF 融合。
- **管理**：左侧栏 **Memory / 记忆** 页做搜索、编辑、删除；**缓存与状态** 页看 L1/L2/L3 命中率、延迟、向量化调用。
- **不脏读**：用户级 `index_version` 作失效锚点，写完立刻读到新版本，旧缓存不可读。

## 该不该装

| 你的情况 | 结论 |
|---|---|
| 每次新会话都要重复交代项目背景、技术栈、约定 | **装**。这是核心场景 |
| 记忆规模在万级以内、单机使用 | **合适**。进程内余弦检索 + 三层缓存够用 |
| 需要多台设备共享同一份记忆 | **当前不做**。数据在 `$DSH_HOME/storages/dsh_memory/`，没有云端账号同步 |
| 希望“真的懂语义” | **要配端点**。`embedding-service/` 或任意 TEI / OpenAI-compatible 服务；不配则退化为词法哈希兜底 |
| 完全离线、不装任何模型 | **可以用，但要认命**。`provider: local` 是词法兜底，不是语义模型 |
| 想让它记住 API key | **会被拦住**。落库前脱敏，密钥不写入 |

## 安装

```text
# A. Plugin Manager（本地路径 / Git / 解压后的 bundle）
plugin_manager install_bundle
  target: <path-to>/dsh-memory

# B. 从 npm 装（已发布 1.0.1）
dsh plugin add dsh-cloud-memory
```

装完确认三件事：

- Settings → Plugins 中 **Cloud memory** 已启用；
- 左侧栏底部出现 **Memory / 记忆** 图标（没出现就刷新一次 Web GUI）；
- Agent 工具列表出现 `memory_search`、`memory_write`、`memory_manage`。

## 快速开始

```text
# 存一条
memory_write  { content: "这个仓库用 pnpm，不用 npm", scope: "project" }

# 换个会话再召回
memory_search { query: "包管理器用哪个", topk: 3 }
```

然后打开左侧栏 **记忆** 页，能看到这条记录、关键词、向量状态；在 **缓存与状态** 页重复搜两次，可以看到 `cache.hit` 从 `false` 变 `true`。

`memory_manage` 承担其余维护动作：`list` / `get` / `update` / `delete` / `stats` / `purge_cache` / `reembed`。

## 接真实 BGE-M3（推荐）

仓库里的 `embedding-service/` 是一个本地 BGE-M3 端点，用来自证语义质量：

```powershell
cd embedding-service
npm install --ignore-scripts --registry=https://registry.npmmirror.com
node prepare-sharp.mjs
node download-model.mjs      # 模型约 570MB，已下载可跳过
node server.mjs              # 加载约 3–5 秒
```

然后在 profile 的 `cordis.patch.yml` 里按 `id: dsh-memory` 配 `embedding.baseUrl`（示例见 [`dsh-memory/examples/bge-m3.profile-patch.yml`](./dsh-memory/examples/bge-m3.profile-patch.yml)），并把 `fallbackToLocal` 设为 `false`——避免把词法哈希向量混进 BGE-M3 的向量空间。

换 embedding 模型后必须全量重算一次：

```text
memory_manage action=reembed force=true
```

## 检索质量（实测，非估算）

16 条记忆、8 条查询、8 个关键词干扰项，`npm run test:semantic`：

| 模式 | top1 | top3 | MRR |
| --- | --- | --- | --- |
| semantic-only (`1.0/0.0`) | **100%** | **100%** | **1.000** |
| keyword-only (`0.0/1.0`) | 50% | 100% | 0.729 |
| hybrid `0.6/0.4`（默认） | 88% | 100% | 0.938 |
| hybrid `0.8/0.2` | 88% | 100% | 0.938 |
| hybrid `0.9/0.1` | 88% | 100% | 0.938 |

- 语义单路 8 条查询全部命中第 1；关键词单路在“同义改写、零词面重叠”上明显不足。
- 混合模式 top3 恒为 100%，top1 为 88%：唯一失手是“团队什么时候总结本周工作？”，关键词通道把“周一开周会”推到第 1。这是 RRF 双通道加分的特性，不是向量质量问题。
- 延迟：单条 embedding 19–50ms（CPU 量化 ONNX），检索未命中约 46ms，缓存命中 <1ms。
- 端点断开时检索返回 `degraded: semantic: fetch failed`，只走关键词通道，语义分数为 `null`，且降级结果不进 300s 缓存。

## 配置

所有字段可选，按 row id `dsh-memory` 覆盖。最常改的几项：

```yaml
- id: dsh-memory
  config:
    userId: local
    embedding:
      provider: tei            # auto | local | tei | openai
      baseUrl: http://127.0.0.1:8090
      model: BAAI/bge-m3
      dim: 1024
      fallbackToLocal: false   # 接真实 BGE-M3 时建议 false
    retrieval:
      wSemantic: 0.6           # 与 wKeyword 之和非法时服务端归一化
      wKeyword: 0.4
      defaultTopK: 8
    cache:
      l3Url: ''                # 例如 redis://127.0.0.1:6379/0；空 = 只用 L1/L2
    security:
      piiMask: true
      allowHardDelete: false
```

完整字段、HTTP API（`/dsh-memory/api/*`）与数据布局见 [`dsh-memory/README.md`](./dsh-memory/README.md)，面向使用者的操作手册见 [`dsh-memory/docs/USAGE.md`](./dsh-memory/docs/USAGE.md)。

## 已知边界

1. **单进程存储**：数据在 Harness 本地 `storages` 下，不包含云端账号同步；多实例共享需自行替换存储介质。
2. **L3 默认关闭**：没有 Redis 时只有 L1/L2，也没有跨实例版本锚点。
3. **端点不可用不混算**：配置真实 BGE-M3 后若端点没起来，语义通道降级为关键字、写入标 `pending`，不会把词法向量混进语义空间。
4. **不自动扫会话日志**：不解释 Session 事件日志；自动写入靠系统提示引导模型调 `memory_write`，或面板手动保存。
5. **无列加密**：脱敏在落库前完成，落盘加密依赖 Harness 存储介质/磁盘加密。
6. **批量非严格事务**：`atomic=true` 会预校验并尽力回滚，底层 KV 无跨记录事务。
7. **无 Config 表单**：bundle 零外部依赖、不导出 schema，所有配置走 `cordis.patch.yml`。
8. **无同义词扩展**：中文用 `Intl.Segmenter('zh')`，未知复合词降级为相邻单字二元组。

## 测试

```bash
npm test            # 7 组离线测试：smoke / http / node-http / edge / cache / redis / chunk
npm run test:semantic   # 需先启动 embedding-service/，真实 BGE-M3 语义质量
```

## 仓库结构

```text
dsh-memory/          # 插件包（真正的 DSH bundle）
  docs/USAGE.md      # 使用者操作手册
  docs/screenshots/  # 面板截图
embedding-service/   # 可选的本地 BGE-M3 验证端点（不随 npm 包发布）
PUBLISHING.md        # GitHub / npm 发布步骤
```

## 实现映射（设计对照）

| 技术方案 | 本插件实现 | 说明 |
| --- | --- | --- |
| Python 3.11 + FastAPI | Harness Host 插件（ESM，零外部依赖） | 业务与接口契约保持同构；不额外起服务 |
| PostgreSQL 16 | Harness `ctx.storage` 的 JSON KV 后端（`per-record` 布局） | 每条记忆一个文件，位于 `$DSH_HOME/storages/dsh_memory/` |
| pgvector HNSW | 进程内归一化向量 + 余弦暴力检索 | 个人记忆规模（万级）下延迟足够；`VectorIndex` 语义保留 |
| PostgreSQL `tsvector` + jieba | 应用层 `Intl.Segmenter('zh')` 分词 + 内存 BM25 | 对应“应用层分词 + `ts_rank_cd`”的取舍，零扩展依赖 |
| BGE-M3（1024 维） | TEI / OpenAI-compatible `/embeddings` 端点 | 配置端点即接入 BGE-M3；维度固定 1024，换维度需全量重算 |
| 本地兜底 | 确定性词法哈希向量（1024 维） | 未配置端点时可用，但属于词法兜底，不是语义模型 |
| Redis L3 | 内置最小 RESP 客户端（`redis://` / `rediss://`） | 默认关闭；配置 `cache.l3Url` 后启用 |
| RRF（k=60） | 加权 RRF，默认 0.6 / 0.4，和非法时服务端归一化 | 单路召回时该路权重按 1.0 处理 |
| 异步批量写入 | 同步批量接口（≤100 条，一次批量向量化） | 与技术方案遗留项一致，未提供 `202 + task_id` |

## License

MIT。见 [LICENSE](./LICENSE)。
