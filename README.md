## 为什么

Gemini API 提供了[免费](https://ai.google.dev/gemini-api/docs/pricing#free)层级，拥有*慷慨的限制额度*，但仍有许多工具仅支持 OpenAI API。

本项目提供一个个人免费的 OpenAI 兼容端点。


## 无服务器？

虽然它在云端运行，但不需要服务器维护。
它可以轻松免费部署到各种提供商（具有适合个人使用的慷慨限制）。

> [!提示]
> 也可以选择[在本地运行](#serve-locally---with-node-deno-bun)代理端点！


## 如何开始

您需要一个个人 Google [API 密钥](https://aistudio.google.com/app/api-keys)。

> [!重要]
> 即使您位于[支持地区](https://ai.google.dev/gemini-api/docs/available-regions#available_regions)之外，
> 使用 VPN 仍然可以获取密钥。

按照以下说明将项目部署到其中一个提供商。
您需要在那里注册一个账户。

如果您选择"按钮部署"，系统将引导您先 fork 仓库，
这对于持续集成 (CI) 是必要的。


### 使用 Vercel 部署

 [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/PublicAffairs/openai-gemini&repository-name=my-openai-gemini)
- 也可以使用 [cli](https://vercel.com/docs/cli) 部署：
  `vercel deploy`
- 本地运行：`vercel dev`
- Vercel _Functions_ [限制](https://vercel.com/docs/functions/limitations)（使用 _Edge_ 运行时）


### 部署到 Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/PublicAffairs/openai-gemini&integrationName=integrationName&integrationSlug=integrationSlug&integrationDescription=integrationDescription)
- 也可以使用 [cli](https://docs.netlify.com/cli/get-started/) 部署：
  `netlify deploy`
- 本地运行：`netlify dev`
- 提供两个不同的 API 基础路径：
  - `/v1`（例如 `/v1/chat/completions` 端点）  
    _Functions_ [限制](https://docs.netlify.com/build/functions/get-started/#synchronous-function)
  - `/edge/v1`  
    _Edge functions_ [限制](https://docs.netlify.com/build/edge-functions/limits/)


### 部署到 Cloudflare

[![Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/PublicAffairs/openai-gemini)
- 也可以手动部署，将 [`src/worker.mjs`](src/worker.mjs) 的内容粘贴到 https://workers.cloudflare.com/playground（参见那里的 `Deploy` 按钮）。
- 也可以使用 [cli](https://developers.cloudflare.com/workers/wrangler/) 部署：
  `wrangler deploy`
- 本地运行：`wrangler dev`
- _Worker_ [限制](https://developers.cloudflare.com/workers/platform/limits/#worker-limits)


### 部署到 Deno

详情参见[这里](https://github.com/PublicAffairs/openai-gemini/discussions/19)。


### 本地运行 - 使用 Node, Deno, Bun

仅适用于 Node：`npm install`。

然后运行 `npm run start` / `npm run start:deno` / `npm run start:bun`。


#### 开发模式（监听源代码更改）

仅适用于 Node：`npm install --include=dev`

然后：`npm run dev` / `npm run dev:deno` / `npm run dev:bun`。


## 如何使用
如果您在浏览器中打开新部署的站点，只会看到 `404 Not Found` 消息。这是正常的，因为 API 不支持直接浏览器访问。
要使用它，您需要在软件设置的相应字段中输入您的 API 地址和 Gemini API 密钥。

> [!注意]
> 并非所有软件工具都允许覆盖 OpenAI 端点，但许多工具支持
>（不过这些设置有时可能隐藏得很深）。

通常，您应该以以下格式指定 API 基础路径：  
`https://my-super-proxy.vercel.app/v1`

相关字段可能标记为 "_OpenAI proxy_"。
您可能需要查看 "_Advanced settings_" 或类似部分。
或者，它可能在某个配置文件中（有关详细信息，请查看相关文档）。

对于某些命令行工具，您可能需要设置环境变量，例如：
```sh
OPENAI_BASE_URL="https://my-super-proxy.vercel.app/v1"
```
或者：
```sh
OPENAI_API_BASE="https://my-super-proxy.vercel.app/v1"
```


## 模型

如果请求中指定的[模型]名称以 "gemini-"、"gemma-" 或 "models/" 开头，则使用指定的模型。
否则，应用以下默认值：

- `chat/completions`: `gemini-flash-latest`
- `embeddings`: `gemini-embedding-001`

[model]: https://ai.google.dev/gemini-api/docs/models


## 内置工具

要使用 **网页搜索** 工具，请在模型名称后添加 ":search"
（例如 "gemini-2.5-flash:search"）。

注意：`annotations` 消息属性尚未实现。


## 媒体

支持 [视觉] 和 [音频] 输入，符合 OpenAI [规范]。
通过 [`inlineData`](https://ai.google.dev/api/caching#Part) 实现。

[vision]: https://platform.openai.com/docs/guides/images-vision?api-mode=chat&format=url#giving-a-model-images-as-input
[audio]: https://platform.openai.com/docs/guides/audio?example=audio-in&lang=curl#add-audio-to-your-existing-application
[specs]: https://platform.openai.com/docs/api-reference/chat/create


## Gemini 特定功能

Gemini 支持一些 OpenAI 模型不具备的功能，
但可以通过 `extra_body` 字段启用。
其中最值得注意的是 [`thinking_config`](https://ai.google.dev/gemini-api/docs/openai#thinking)。

有关更多详情，请参阅 [Gemini API 文档](https://ai.google.dev/gemini-api/docs/openai#extra-body)。

---

## 支持的 API 端点和适用参数

- [x] `chat/completions`

  目前，大多数适用于两个 API 的参数已实现。
  <details>

  - [x] `messages`
      - [x] `content`
      - [x] `role`
          - [x] "system" (=>`system_instruction`)
          - [x] "user"
          - [x] "assistant"
          - [x] "tool"
      - [x] `tool_calls`
  - [x] `model`
  - [x] `frequency_penalty`
  - [ ] `logit_bias`
  - [ ] `logprobs`
  - [ ] `top_logprobs`
  - [x] `max_tokens`, `max_completion_tokens`
  - [x] `n` (`candidateCount` <8, 不适用于流式传输)
  - [x] `presence_penalty`
  - [x] `reasoning_effort`
  - [x] `response_format`
      - [x] "json_object"
      - [x] "json_schema" (OpenAPI 3.0 schema 对象的选定子集)
      - [x] "text"
  - [x] `seed`
  - [x] `stop`: string|array (`stopSequences` [1,5])
  - [x] `stream`
  - [x] `stream_options`
      - [x] `include_usage`
  - [x] `temperature` (OpenAI 为 0.0..2.0，但 Gemini 支持到无穷大)
  - [x] `top_p`
  - [x] `tools`
  - [x] `tool_choice`
  - [ ] `parallel_tool_calls` (在 Gemini 中始终启用)
  - [x] [`extra_body`](#gemini-specific-functions)

  </details>
- [ ] `completions`
- [x] `embeddings`
  - [x] `dimensions`
- [x] `models`