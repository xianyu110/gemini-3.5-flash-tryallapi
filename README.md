# Gemini 3.5 Flash API 调用教程：用 TryAllAPI 做 OpenAI 兼容对话接入

> **Gemini 3.5 Flash**（TryAllAPI 模型 ID：`gemini-3.5-flash`）是 Google 的对话模型。价格接口标签为「对话 / 工具 / 识图」。广场描述称其为 GA 的 Flash 档，面向 agent 执行、编码与长程任务。本文记录如何通过聚合站 **[TryAllAPI](https://tryallapi.com/)**，从模型广场 / 价格页选型、读基价与分组倍率，到 `POST /v1/chat/completions` 的完整接入流程。价格与分组倍率取数 **2026-10-26（北京）**，**以页面实时为准**；示例仅为请求形态说明，未跑通真实长任务计费。

> 📊 **实测汇总**：本文模型 `gemini-3.5-flash` 的实时价格、分组倍率与模型广场实操截图核验见 [tryallapi-hub 专页](https://xianyu110.github.io/tryallapi-hub/models/gemini-3.5-flash.html)；全部 278 个在架模型目录见 [全模型实测汇总](https://xianyu110.github.io/tryallapi-hub/)。

**Keywords:** Gemini 3.5 Flash · gemini-3.5-flash · TryAllAPI · OpenAI 兼容 · Gemini · `/v1/chat/completions`

---

## 目录

- [一、为什么用聚合站调 Google Gemini](#一为什么用聚合站调-google-gemini)
- [二、在价格页 / 模型广场找到 Gemini 3.5 Flash](#二在价格页-模型广场找到-gemini-35-flash)
- [三、模型怎么选：与相邻档对照](#三模型怎么选与相邻档对照)
- [四、价格怎么读](#四价格怎么读)
- [五、调用流程：Key → Base URL → chat/completions](#五调用流程key-base-url-chatcompletions)
- [六、curl / SDK 最小示例](#六curl-sdk-最小示例)
- [七、常见注意](#七常见注意)
- [FAQ](#faq)
- [八、小结与试用入口](#八小结与试用入口)

---

## 一、为什么用聚合站调 Google Gemini

只用 Google Gemini、能走 Google AI Studio / Vertex AI 充值开票时，直连往往最干净；如果项目里还要同时调 GPT、Claude、Gemini、国内模型，为每家维护一套 Key 和重试逻辑也比较散。

聚合站（如 [TryAllAPI](https://tryallapi.com/)）的常见价值：

1. **统一鉴权**：一个 Bearer Key，切换 `model` 字段即可试不同模型；
2. **OpenAI 兼容形态**：Base URL 固定为 `https://tryallapi.com/v1`，Cursor / Dify / 各类 SDK 改地址即可；
3. **模型广场可对照**：标签、分组倍率、端点类型一目了然。

代价是多一跳：延迟与可用性取决于分组上游，建议先用小流量探针。注册试用入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 二、在价格页 / 模型广场找到 Gemini 3.5 Flash

打开 [价格页](https://tryallapi.com/pricing) 或模型广场，按供应商 **Google**、类型 **对话**、关键词 `gemini-3.5-flash` 筛选。详情卡截图如下：

![Gemini 3.5 Flash 模型广场详情卡：模型 ID、API 与分组价格](docs/model-square.png)

详情卡要点（取自价格接口 2026-10-26 快照）：

| 字段 | 内容 |
| --- | --- |
| **模型 ID** | `gemini-3.5-flash` |
| **供应商** | Google |
| **标签** | 对话、工具、识图 |
| **端点类型** | `openai`（`POST /v1/chat/completions`）、`gemini` |
| **可用分组** | Aistudio-Gemini-1、Aistudio-Gemini-2、Aistudio-Gemini-3、Aistudio-Gemini-4、Anti-Gemini-1、Cli-Gemini-1、Vertex-Gemini-1、Vertex-Gemini-2、Vertex-Gemini-3 |
| **计费** | 按量（token） |

文中 UI 品牌可能显示为模型广场 / 第三方壳，实际对接产品以 [TryAllAPI](https://tryallapi.com/) 控制台与价格页为准。

---

## 三、模型怎么选：与相邻档对照

只根据价格接口可见信息做对照，**不编造未出现的能力差异**。基价按价格接口 `model_ratio` / `completion_ratio` 换算（$/1M，未乘分组倍率）：

| 模型 ID（可见） | 标签 | 基价 输入 / 输出 | 怎么理解 |
| --- | --- | --- | --- |
| **`gemini-3.5-flash`** | 对话、工具、识图 | $1.5 / $9 | 本文主线：3.5 Flash GA；Agent / 编码 / 长程任务 |
| `gemini-3.5-flash-lite` | 对话、工具、识图 | $0.3 / $2.5 | 同代更便宜的 Lite；高并发子代理 / 文档解析常用 |
| `gemini-3.6-flash` | 对话、工具、识图 | $0.75 / $3.75 | 相邻可见 Flash ID；换档只改 model |
| `gemini-3.7-flash` | 对话、识图、工具 | $0.75 / $3.75 | 相邻可见 Flash ID；换档只改 model |
| `gemini-3.8-flash` | 对话、识图、工具 | $0.75 / $3.75 | 相邻可见 Flash ID；换档只改 model |

实务上：经 TryAllAPI 调用统一写 `gemini-3.5-flash`；遇限流或分组无货，再在同厂商可见 ID 之间切换，而不是改 Base URL。

---

## 四、价格怎么读

对话模型常见公式：**≈ 基价 × 分组倍率**（以控制台为准）。取数快照：**2026-10-26（北京）**；**以页面实时为准**。

### 基价（每百万 tokens，由价格接口换算）

| 计费项 | 基价（$/1M，未乘分组） |
| --- | --- |
| 输入 | **$1.5** |
| 输出 | **$9** |
| 缓存读 | **$0.15** |

价格接口中 `gemini-3.5-flash` 为 `model_ratio=0.75`、`completion_ratio=6`、`cache_ratio=0.1`，换算基价输入 $1.5、输出 $9、缓存读 $0.15。公开接口按 **基价 × group_ratio** 估算即可；**实际扣费以控制台为准**。

### 分组价格估算（基价 × group_ratio，$/1M）

| 分组 | group_ratio | 输入估 | 缓存输入估 | 输出估 |
| --- | --- | --- | --- | --- |
| **Anti-Gemini-1** | 0.14706 | ≈ $0.2206 | ≈ $0.02206 | ≈ $1.324 |
| **Cli-Gemini-1** | 0.14706 | ≈ $0.2206 | ≈ $0.02206 | ≈ $1.324 |
| **Aistudio-Gemini-1** | 0.35294 | ≈ $0.5294 | ≈ $0.05294 | ≈ $3.176 |
| **Vertex-Gemini-1** | 0.4 | ≈ $0.6 | ≈ $0.06 | ≈ $3.6 |
| **Aistudio-Gemini-2** | 0.52942 | ≈ $0.7941 | ≈ $0.07941 | ≈ $4.765 |
| **Vertex-Gemini-2** | 0.6 | ≈ $0.9 | ≈ $0.09 | ≈ $5.4 |
| **Aistudio-Gemini-3** | 0.88236 | ≈ $1.324 | ≈ $0.1324 | ≈ $7.941 |
| **Vertex-Gemini-3** | 1.8 | ≈ $2.7 | ≈ $0.27 | ≈ $16.2 |
| **Aistudio-Gemini-4** | 1.91178 | ≈ $2.868 | ≈ $0.2868 | ≈ $17.21 |

**最终扣费以控制台流水为准**。

---

## 五、调用流程：Key → Base URL → chat/completions

```text
控制台创建 API Key（选本模型 enable_groups 中的分组）
  → Base URL = https://tryallapi.com/v1
  → POST /v1/chat/completions   （model=gemini-3.5-flash）
  → 读 choices[0].message.content（或流式 delta）
```

建议：

- **超时**：长输出 / 思考模式建议开流式并调高 timeout；
- **密钥**：只放环境变量（如 `TRYALLAPI_KEY`），勿提交仓库；
- **Gemini 原生**：价格接口标注支持 `gemini` 端点类型，具体配置以站点说明为准；本文以 OpenAI 兼容为主。

---

## 六、curl / SDK 最小示例

占位 Key `sk-xxx`（**不要**填入真实 Key）。

### 1）OpenAI 兼容 chat/completions

```bash
curl -sS https://tryallapi.com/v1/chat/completions \
  -H 'Authorization: Bearer sk-xxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "gemini-3.5-flash",
    "messages": [
      {"role": "user", "content": "用三句话说明如何给这段代码写边界测试。"}
    ]
  }'
```

### 2）Python（OpenAI SDK）

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-xxx",  # 建议改为读取环境变量
    base_url="https://tryallapi.com/v1",
    timeout=180,
)

r = client.chat.completions.create(
    model="gemini-3.5-flash",
    messages=[{"role": "user", "content": "把这份需求拆成可执行的验收清单（不超过 8 条）。"}],
)
print(r.choices[0].message.content)
```

Cursor：Settings → Models → OpenAI API Key + Override Base URL `https://tryallapi.com/v1` → 自定义模型 `gemini-3.5-flash`。Dify：OpenAI-API-compatible，endpoint 填 `https://tryallapi.com/v1`。

---

## 七、常见注意

1. **模型名**：请求体 `"model"` 必须写广场上的精确 ID `gemini-3.5-flash`（大小写敏感）；写混容易 404。
2. **基价 × 倍率**：估算用价格接口快照；峰谷 / 促销字段若页面另有说明，以控制台为准。
3. **分组**：403 多为分组无货，换 `enable_groups` 里其他分组；低倍率分组先抽检质量与延迟。
4. **报错速查**：401 查 Bearer / 令牌；404 确认模型名且 base_url 含 `/v1`；429 退避或换分组。
5. **合规**：第三方聚合不是 Google 官方服务，敏感代码先看条款。

---

## FAQ

### Gemini 3.5 Flash 的模型 ID 是什么？

TryAllAPI 上是 **`gemini-3.5-flash`**。请求体 `"model"` 填该字符串。

### TryAllAPI 的对话 endpoint 是什么？

- Base URL：`https://tryallapi.com/v1`
- 对话：`POST /v1/chat/completions`
- 价格接口同时标注 `gemini` 端点类型，具体配置以站点说明为准。

### 基价大概是多少？

按 2026-10-26 价格接口快照：输入约 $1.5 / 输出约 $9 / 缓存读约 $0.15（$/1M，未乘分组）。再 × `group_ratio` 得分组估价；**以页面实时为准**。

### 如何试用 TryAllAPI？

站点首页：[https://tryallapi.com/](https://tryallapi.com/)；注册试用入口：[https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A)。

---

## 八、小结与试用入口

把 Gemini 3.5 Flash 接到业务里，核心是：**在价格页确认 model id 与 OpenAI 兼容 Base URL → 读懂基价 × 分组倍率 → 用 chat/completions 先跑通非流式 ping，再开流式 / 接工具调用**。

| 资源 | 链接 |
| --- | --- |
| TryAllAPI 首页 | [https://tryallapi.com/](https://tryallapi.com/) |
| 注册试用（aff） | [https://tryallapi.com/register?aff=5A6A](https://tryallapi.com/register?aff=5A6A) |
| 实测汇总（本文模型） | [tryallapi-hub · gemini-3.5-flash](https://xianyu110.github.io/tryallapi-hub/models/gemini-3.5-flash.html) |
| 价格页 | [tryallapi.com/pricing](https://tryallapi.com/pricing) |

价格取数 2026-10-26（北京），以页面实时为准。

---

## License

本文档以个人接入笔记形式发布，示例代码可自由复用。截图与模型广场文案归原平台；价格以实时页面为准。TryAllAPI 为第三方聚合，非 Google 官方产品。
