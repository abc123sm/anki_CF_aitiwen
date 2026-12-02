# Anki 插件：CF worker AI提问

这是一个Anki插件，允许您在卡片复习时一键调用AI（通过Cloudflare Workers或其他API）并将结果自动填入指定字段（需要配合1020366288插件）。

## 调用方式
卡片模板中添加按钮  
例 `<div style='font-size: 40px'><button onclick="pycmd('CF_aiGenerate')" style="padding: 10px 1px; background: #3d8b40;color:#3d4b40; font-size: 14px;float: right">——</button>`

## 功能特性

- **一键调用**：在卡片模板中添加一个按钮，即可快速向AI提问。
- **高度可配置**：支持自定义 API Key、模型、系统提示词、上下文对话等。
- **智能上下文**：支持配置多轮对话作为上下文，让AI的回答更符合你的期望。
- **无缝体验**：优化了与 `Edit Field During Review` 插件的兼容性，更新解析后无需刷新卡片。
- **自动创建配置**：首次使用时会自动生成配置文件，简化初始设置。

## 安装与配置
1.  **安装插件与依赖插件**：
    *   通过 [AnkiWeb](https://ankiweb.net/shared/info/8664763) 页面下载，或使用代码 `[8664763]` 安装。
    *   或通过 [Github releases](https://github.com/abc123sm/anki_CF_aitiwen/releases) 页面下载，并解压至anki插件目录。
    *   通过 [AnkiWeb](https://ankiweb.net/shared/info/1020366288) 页面下载，或使用代码 `[1020366288]` 安装依赖插件Edit Field During Review。

2.  **获取 API Key**：
    *   参考下方的 **CF AI worker部署说明** 部署一个自己的CF AI worker
    *   访问 [qwen-free-api](https://github.com/LLM-Red-Team/qwen-free-api)部署反代API。
    *   PS1. 其他反代AI大概也行
    *   PS2. 这些反代项目都被投毒了，需要自己删除有毒的代码构建


3.  **配置插件**：
    *   在 Anki 主界面，点击菜单栏的 **工具 > AI提问配置**。
    *   将你获取的 Authorization 填入 `Authorization` ，如  `Bearer abc123sm` 。
    *   根据你的卡片模板，设置 `提问字段` (例如：`Expression`) 和 `回答字段` (例如：`Edit`)。
    *   （可选）根据你的需求修改系统提示词和其他参数。
    *   点击 "保存"。

4.  **在卡片模板中添加按钮**：
    *   这是**必须**的步骤！你需要手动在你的卡片模板中添加一个按钮来触发AI。
    *   打开 Anki 的 **工具 > 管理笔记类型**，选择你使用的笔记类型，然后点击 **卡片...**。
    *   在“正面模板”或“背面模板”的 HTML 代码中，找到一个合适的位置，粘贴以下代码：
	
    ```html
    <button onclick="pycmd('CF_aiGenerate')" style="padding: 10px 1px; background: #3d8b40; font-size: 14px;">AI提问</button>
    ```

## CF AI worker部署说明
0. 有一个CF账号，并且有域名，绑定信用卡等前置操作
1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com)
2. 创建新的Worker，如 `anki-ai-proxy`
3. 将 `CF worker示例.js`的内容粘贴进去
4. 修改第9行的Bearer Token（改成你自己的）
5. 保存并部署
6. 测试可用性（可选）
	网址改成你的，token改成你的
```
curl -X POST "https://anki-ai-proxy.abc123sm.workers.dev" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer abc123sm" \
  -d '{
    "messages": [{"role": "user", "content": "こんにちは"}],
    "model": "@cf/ibm-granite/granite-4.0-h-micro"
  }'
```


## 部署示例.js
```js
// 支持通过 chat_template_kwargs 关闭思考的模型
const NO_THINK_TEMPLATE_MODELS = new Set([
  "@cf/google/gemma-4-26b-a4b-it",
]);

// 支持通过 reasoning_effort 关闭思考的模型（需 Workers Paid 或预充 AI Gateway 额度）
const REASONING_EFFORT_MODELS = new Set([
  "@cf/deepseek-ai/deepseek-v4.1-flash-1017",
]);

export default {
  async fetch(request, env) {
    // 处理 CORS 预检请求
    if (request.method === "OPTIONS") {
      return new Response(null, {
        headers: {
          "Access-Control-Allow-Origin": "*",
          "Access-Control-Allow-Methods": "POST, OPTIONS",
          "Access-Control-Allow-Headers": "Content-Type, Authorization",
        },
      });
    }

    // 只允许 POST
    if (request.method !== "POST") {
      return new Response("Method Not Allowed", { status: 405 });
    }

    // Bearer Token 验证（推荐在 CF Worker 设置 -> 变量与机密 中配置 AUTH_TOKEN，或直接修改下方默认值）
    const rawToken = env.AUTH_TOKEN || "Bearer abc123sm";
    const EXPECTED_TOKEN = rawToken.startsWith("Bearer ")
      ? rawToken
      : `Bearer ${rawToken}`;

    const auth = request.headers.get("Authorization");
    if (!auth || auth !== EXPECTED_TOKEN) {
      return new Response("Unauthorized", { status: 401 });
    }

    let body;
    try {
      body = await request.json();
    } catch {
      return new Response("Invalid JSON", { status: 400 });
    }

    const messages = body.messages;
    if (!Array.isArray(messages)) {
      return new Response("Missing messages", { status: 400 });
    }

    // 默认使用免费层综合体验最好的 Gemma 4
    const model = body.model || "@cf/google/gemma-4-26b-a4b-it";

    try {
      // 组装调用参数（Anki 插件目前仅支持非流式响应）
      const aiParams = {
        messages,
        stream: false,
      };

      // 按模型关闭思考模式，确保 Anki 复习时秒出结果
      if (NO_THINK_TEMPLATE_MODELS.has(model)) {
        aiParams.chat_template_kwargs = { enable_thinking: false };
        aiParams.max_completion_tokens =
          body.max_completion_tokens ?? body.max_tokens ?? 1024;
      } else if (REASONING_EFFORT_MODELS.has(model)) {
        aiParams.reasoning_effort = body.reasoning_effort ?? "none";
        aiParams.max_completion_tokens =
          body.max_completion_tokens ?? body.max_tokens ?? 1024;
      }

      // 调用 AI 模型
      const result = await env.AI.run(model, aiParams);

      // 调试日志
      console.log("使用模型:", model);

      // 提取回复内容（兼容 OpenAI 格式、IBM Granite 嵌套格式与 CF 旧版 response 格式）
      let replyContent = "";

      if (result?.choices && result.choices.length > 0) {
        const message = result.choices[0]?.message;
        const content = message?.content;

        if (typeof content === "string") {
          replyContent = content;
        } else if (content && typeof content === "object" && content.choices) {
          // 兼容 IBM Granite 等模型的嵌套结构
          replyContent =
            content.choices[0]?.message?.content || JSON.stringify(content);
        } else if (message?.reasoning_content || message?.reasoning) {
          // 兜底：若模型因思考耗尽 token 导致正文为空
          replyContent =
            result.choices[0]?.finish_reason === "length"
              ? "模型思考过程超出最大输出限制，请关闭思考模式或调大 max_completion_tokens"
              : (message.reasoning_content || message.reasoning);
        }
      } else if (typeof result?.response === "string") {
        replyContent = result.response;
      } else {
        replyContent =
          typeof result === "string" ? result : JSON.stringify(result);
      }

      // 统一清理可能残留的 <think>...</think> 标签，防止污染 Anki 卡片字段
      replyContent = (replyContent || "")
        .replace(/<think>[\s\S]*?<\/think>/gi, "")
        .trim();

      // 返回标准 OpenAI 格式
      return new Response(
        JSON.stringify({
          choices: [
            {
              message: {
                role: "assistant",
                content: replyContent || "AI未返回有效回复",
              },
            },
          ],
        }),
        {
          headers: {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*",
          },
        }
      );
    } catch (error) {
      const errMsg = error?.message || String(error);
      console.error("AI调用失败:", errMsg);
      return new Response(
        JSON.stringify({
          error: "AI模型调用失败",
          details: errMsg,
        }),
        {
          status: 500,
          headers: {
            "Content-Type": "application/json",
            "Access-Control-Allow-Origin": "*",
          },
        }
      );
    }
  },
};
```

## **示例模板**
### 正面模板
```html
{{Audio}}
<div>{{Snapshot}}</div>
<div>{{am-highlighted}}</div>

<script>
function copyReading(button) {
  // 从按钮的anniu属性获取特定字段的内容
  const readingText = button.getAttribute('data-copy-anniu');
  
  // 创建临时textarea元素
  const textarea = document.createElement('textarea');
  textarea.value = readingText;
  document.body.appendChild(textarea);
  
  // copy
  textarea.select();
  document.execCommand('copy');
  
  // delete
  document.body.removeChild(textarea);
  
  // update
  const originalText = button.textContent;
  button.textContent = '搞掂';
  button.classList.add('copied');
}
</script>
```
### 背面模板
```html
<button class="copy-btn" onclick="copyReading(this)" data-copy-anniu="{{Expression}}">复制</button>
<div>{{am-highlighted}}</div>
<div>{{Snapshot}}</div>
<button onclick="pycmd('aiGenerate')" style="padding: 10px 1px; background: #3d8b40;color:#3d8b40; font-size: 14px;float: right">——</button><div style='font-size: 40px'><button onclick="pycmd('CF_aiGenerate')" style="padding: 10px 1px; background: #3d8b40;color:#3d4b40; font-size: 14px;float: right">——</button>{{edit:Meaning}}</div>

<div style='font-size: 25px; text-align:start'>{{edit:Edit}}</div>

```
### CSS样式
```css
.card {
  font-family: arial;
  font-size: 50px;
  text-align: center;
  color: #CDC8B1;
  background-color: #25390c;##f1e5c9;
}
.card.nightMode {
  font-family: arial;
  font-size: 50px;
  text-align: center;
  color: #8B8878;
  #background-color: #25390c;
}

.expression{
  font-size: 40px;
}
[morph-status=unknown] { color: red; }
[morph-status=learning] { color: #1E90FF; }
[morph-status=known] { color: green; }


.copy-btn {
  padding: 10px 1px;
  background-color: #3d8b40;
  font-size: 18px;     /* 可用 !important增大字体 */
  float: left;
}

.copy-btn.copied {
  background-color: #666;
}

```


## 效果预览
<img alt="效果预览" src="https://github.com/abc123sm/anki_CF_aitiwen/raw/main/pic/1.png" />

因为使用的字段不同，所以可以与[AI提问](https://github.com/abc123sm/anki_aitiwen)共存（一个是 CF_aiGenerate，一个是 aiGenerate）
<img alt="共存" src="https://github.com/abc123sm/anki_CF_aitiwen/raw/main/pic/3.png" />

## 插件设置参考
### CF AI worker
<img alt="CF AI worker" src="https://github.com/abc123sm/anki_CF_aitiwen/raw/main/pic/4.png" />

### 反代API
<img alt="反代API" src="https://github.com/abc123sm/anki_CF_aitiwen/raw/main/pic/2.png" />

## 模型

### CF 模型价格与免费额度说明

Cloudflare Workers AI 每天提供 **10,000 Neurons 免费额度**（约合 $0.11/天，UTC 00:00 重置），对于个人刷 Anki 来说一般完全够用。

- [Workers AI 模型列表](https://developers.cloudflare.com/workers-ai/models/)
- [Workers AI 官方定价与 Neurons 换算](https://developers.cloudflare.com/workers-ai/platform/pricing/)

> **注意**：Cloudflare 将部分最新前沿大模型设为 **Workers Paid 套餐（或预充 AI Gateway 额度）专属**，纯免费账号调用会直接报错（错误码 `5035`）。免费用户请优先从下方「免费可用」的模型中选择。

---

### 模型个人使用体验（免费层可用）

> 下方「每日免费约可刷」按携带 6 轮对话提示（约 1,500 输入 token + 300 输出 token）粗略估算。

#### 🌟 首选推荐（综合最佳）

- **`@cf/google/gemma-4-26b-a4b-it`**（**目前最推荐**）
  - 价格：输入 $0.10 / 输出 $0.30 per M tokens（9,091 / 27,273 Neurons）
  - 每日免费约可刷：**400+ 张**
  - 体验：效果好、速度快、多语言与格式遵循能力强，默认不开启思考，配合新版 `worker.js` 直接秒出注释，性价比最高。

#### 👍 稳定好用（经典推荐）

- **`@cf/google/gemma-3-12b-it`**
  - 价格：输入 $0.345 / 输出 $0.556 per M tokens（每日免费约 160 张）
  - 体验：挺好用，稳定不爆英文，天生无思考模式干扰。
- **`@cf/meta/llama-3.3-70b-instruct-fp8-fast`**
  - 价格：输入 $0.293 / 输出 $2.253 per M tokens（每日免费约 95 张）
  - 体验：70B 参数理解很稳，但输出偏贵，适合每天刷卡量在 100 张以内。

#### 💰 便宜 / 超大刷卡量

- **`@cf/meta/llama-3.2-3b-instruct`**：便宜档里表现不错的，推荐（输入 $0.051 / 输出 $0.335，每日约 600 张）
- **`@cf/ibm-granite/granite-4.0-h-micro`**：最便宜，但有些时候会给英文（输入 $0.017 / 输出 $0.112）
- **`@cf/meta/llama-3.2-1b-instruct`**：挺便宜，但有时给英文，幻觉也多（输入 $0.027 / 输出 $0.201）
- **`@cf/meta/llama-3.1-8b-instruct-fp8-fast`**：容易天天爆英文……（输入 $0.045 / 输出 $0.384）
- **`@cf/meta/llama-2-7b-chat-fp16`**：贵还喜欢爆英文，不建议（输入 $0.556 / 输出 $6.667）

---

### 🚫 避坑清单（千万不要用 / 不可用）

#### 1. 推理模型 / 极易超时（不适合 Anki 快速复习场景）

- **`@cf/zai-org/glm-4.7-flash`**：原生强思考模型，多轮上下文下极易卡超 60 秒超时，体验极差。
- **`@cf/deepseek-ai/deepseek-r1-distill-qwen-32b`**：速度很慢、输出极耗额度、结果乱给。
- **`@cf/qwen/qwq-32b`**：同上，纯推理模型太慢。
- **`@cf/mistral/mistral-7b-instruct-v0.1`**：老旧小模型，效果差。

#### 2. 官方已弃用

- **`@cf/qwen/qwen3-30b-a3b-fp8`**：官方已于 2026-11-20 标记弃用（而且此前就爱给一堆文法解释，经常无视「避免使用语法术语」的要求）。

#### 3. 免费账号无法调用（需 Workers Paid 套餐）

以下前沿模型在纯 Workers Free 账号下调用会直接返回 500（CF 内部错误码 `5035`），如已开通 Workers Paid 计划可自行尝试：

- `@cf/deepseek-ai/deepseek-v4.1-flash-1017`（及 `deepseek-v4` 系列；新版 `worker.js` 已内置 `reasoning_effort: "none"` 关思考适配）
- `@cf/zai-org/glm-5.2` / `@cf/zai-org/glm-5.3` / `@cf/zai-org/glm-5.3-flash`
- `@cf/moonshotai/kimi-k2.6` / `@cf/moonshotai/kimi-k2.7-code`

## 问题反馈

如果你遇到任何问题或有功能建议，欢迎到本项目的 [GitHub Issues](https://github.com/abc123sm/anki_CF_aitiwen/issues) 页面提交。  
或者 [这个TG频道](https://t.me/Subs2srs/179)。

## 更新
2026/12/02 修改了worker.js与模型推荐，插件主代码没动
