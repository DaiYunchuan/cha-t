# Nuxt AI 聊天机器人模板

[![Nuxt UI](https://img.shields.io/badge/Made%20with-Nuxt%20UI-00DC82?logo=nuxt&labelColor=020420)](https://ui.nuxt.com)

功能完整的 AI 聊天机器人 Nuxt 应用程序，具有身份验证、聊天历史记录、可折叠侧边栏、键盘快捷键、明暗模式、命令面板等。使用 [Nuxt UI](https://ui.nuxt.com) 组件构建，并与 [AI SDK](https://ai-sdk.dev) 集成，提供完整的聊天体验。

- [在线演示](https://chat-template.nuxt.dev/)
- [文档](https://ui.nuxt.com/docs/getting-started/installation/nuxt)

<a href="https://chat-template.nuxt.dev/" target="_blank">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://ui.nuxt.com/assets/templates/nuxt/chat-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://ui.nuxt.com/assets/templates/nuxt/chat-light.png">
    <img alt="Nuxt AI 聊天机器人模板" src="https://ui.nuxt.com/assets/templates/nuxt/chat-light.png">
  </picture>
</a>

> Vue 的聊天模板位于 https://github.com/nuxt-ui-templates/chat-vue。

## 功能

- ⚡️ **流式 AI 消息** 由 [AI SDK](https://ai-sdk.dev) 提供支持，支持思考/推理
- 🤖 **多模型支持** — 通过 [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) 支持 Claude Haiku 4.5、Gemini 3 Flash 和 GPT-5 Nano
- 🔍 **网络搜索** 内置提供商工具（Anthropic、OpenAI）
- 📊 **图表和天气** 工具调用，具有丰富的 UI 渲染
- 🔐 **身份验证** 通过 GitHub OAuth 使用 [nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils)
- 💾 **聊天历史持久化** 使用 SQLite 数据库（生产环境使用 [Turso](https://turso.tech)）和 [Drizzle ORM](https://orm.drizzle.team)
- 📎 **文件上传** 支持拖拽，使用 [NuxtHub Blob](https://hub.nuxt.com/docs/blob)（需要身份验证）
- ✨ **Markdown 渲染** 通过 [Comark](https://comark.dev) 支持流式代码高亮

## 快速开始

```bash
npm create nuxt@latest -- -t ui/chat
```

## 部署自己的

[![使用 Vercel 部署](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fnuxt-ui-templates%2Fchat&repository-name=chat&env=NUXT_OAUTH_GITHUB_CLIENT_ID%2CNUXT_OAUTH_GITHUB_CLIENT_SECRET%2CNUXT_SESSION_PASSWORD&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22tursocloud%22%2C%22productSlug%22%3A%22database%22%2C%22protocol%22%3A%22storage%22%7D%2C%7B%22type%22%3A%22blob%22%7D%5D&demo-title=Nuxt+Chat+Template&demo-description=An+AI+chatbot+template+with+GitHub+authentication+and+persistent+chat+history+powered+by+Vercel+AI+SDK.&demo-url=https%3A%2F%2Fchat-template.nuxt.dev&demo-image=https%3A%2F%2Fui.nuxt.com%2Fassets%2Ftemplates%2Fnuxt%2Fchat-dark.png)

## 设置

确保安装依赖项：

```bash
pnpm install
```

运行数据库迁移：

```bash
pnpm db:migrate
```

> [!NOTE]
> 在生产环境中，配置您的数据库连接。在 Vercel 上，添加 [Turso 集成](https://vercel.com/integrations/turso) 以自动配置 `TURSO_DATABASE_URL` 和 `TURSO_AUTH_TOKEN`。

### AI 集成

此模板使用 [Vercel AI SDK](https://ai-sdk.dev/) 进行流式 AI 响应，支持通过 [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) 的多个提供商。在 Vercel 上部署时，AI Gateway 会自动配置。

对于本地开发，请在 `.env` 中设置您的 API 密钥：

```bash
AI_GATEWAY_API_KEY=<your-vercel-ai-gateway-api-key>
```

> [!TIP]
> 使用 [Vercel AI Gateway](https://vercel.com/docs/ai-gateway)，您不需要为 OpenAI、Anthropic 等单独的 API 密钥。它通过单个端点提供统一 API，以访问数百个模型，具有自动负载均衡、回退和支出监控。

### 身份验证（可选）

此模板使用 [nuxt-auth-utils](https://github.com/atinux/nuxt-auth-utils) 通过 GitHub OAuth 进行身份验证。

要启用身份验证，[创建 GitHub OAuth 应用程序](https://github.com/settings/applications/new) 并设置：

```bash
NUXT_OAUTH_GITHUB_CLIENT_ID=<your-github-oauth-app-client-id>
NUXT_OAUTH_GITHUB_CLIENT_SECRET=<your-github-oauth-app-client-secret>
NUXT_SESSION_PASSWORD=<your-password-minimum-32-characters>
```

### Blob 存储（可选）

此模板使用 [NuxtHub Blob](https://hub.nuxt.com/docs/blob) 进行文件上传，支持多种存储驱动：

- **本地文件系统**（开发环境的默认设置，存储在 `.data/blob`）
- **[Vercel Blob](https://vercel.com/docs/vercel-blob)**（部署到 Vercel 时自动配置）
- **[Cloudflare R2](https://hub.nuxt.com/docs/blob#set-a-driver)**（部署到 Cloudflare 时）
- **[Amazon S3](https://hub.nuxt.com/docs/blob#set-a-driver)**（手动配置）

对于 **Vercel Blob**，从 Vercel 仪表板（项目 → 存储）为您的项目分配 Blob 存储，然后为本地开发设置令牌：

```bash
BLOB_READ_WRITE_TOKEN=<your-vercel-blob-token>
```

> [!NOTE]
> 文件上传需要身份验证。请参阅 [NuxtHub Blob 文档](https://hub.nuxt.com/docs/blob#set-a-driver) 以配置其他存储驱动。

## Development Server

Start the development server on `http://localhost:3000`:

```bash
pnpm dev
```

## Production

Build the application for production:

```bash
pnpm build
```

Locally preview production build:

```bash
pnpm preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

## Renovate integration

Install [Renovate GitHub app](https://github.com/apps/renovate/installations/select_target) on your repository and you are good to go.
