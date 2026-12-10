# AGI Engine · 免费 DeepSeek 底座（一键部署）

> 给 [AGI Engine App](https://fnhiq23.github.io/agi-engine-landing/app.html) 用的**免费、稳定、无需 GPU** 的 DeepSeek 输出底座。
> 部署在 Cloudflare Workers AI 免费层，跑 **DeepSeek-R1-Distill-32B**，OpenAI 兼容，带 CORS，鉴权藏服务端。

## 一键部署（约 1 分钟，无需命令行 / 无需 Token / 无需信用卡）

点击下方按钮 → 用你的 **GitHub 账号登录 Cloudflare**（没有就 GitHub 一键注册）→ 点 Deploy → 完成。

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/Fnhiq23/agi-base-deploy)

> 按钮打不开可用这个链接：https://deploy.workers.cloudflare.com/?url=https://github.com/Fnhiq23/agi-base-deploy

部署完成后，Cloudflare 会给你一个地址，形如：

```
https://agi-engine-deepseek-base.<你的名字>.workers.dev
```

## 接入 App（复制粘贴，30 秒）

1. 打开 App → **Settings →「∞ 接力生成 · 免费通道池」**
2. 预设选 **Custom**，填写：
   - **端点**：`https://agi-engine-deepseek-base.<你的名字>.workers.dev/v1/chat/completions`
   - **模型**：`@cf/deepseek-ai/deepseek-r1-distill-qwen-32b`
   - **Key**：留空
3. 点「添加通道」。完成 —— 现在 App 的永动引擎会把 DeepSeek-R1 作为稳定底座，公共通道限流时自动切过来。

## 怎么验证成功

浏览器打开 `https://agi-engine-deepseek-base.<你的名字>.workers.dev/health`：
看到 `{"ok":true,"authMode":"binding",...}` 就是部署成功。

## 它是怎么工作的

- **Cloudflare Workers AI 免费层**：每天 10,000 Neurons（约上千次对话），无需信用卡。
- **Workers AI binding**：`wrangler.toml` 里 `[ai] binding = "AI"`，部署时自动绑定，无需管理 API Token。
- **OpenAI 兼容**：`/v1/chat/completions`，App 直接当自定义通道填。
- **CORS + 藏鉴权**：Worker 补 CORS 头，鉴权在服务端，前端不含任何密钥。
- **模型轮换**：R1 蒸馏 32B 额度用尽时自动切 Llama-3.3-70B / Qwen-72B。

## 安全

建议部署后在该 Worker 的 **Settings → Variables and Secrets** 加一个 Secret `ACCESS_KEY`（你自定），
然后在 App 通道 Key 里填同样值。这样别人拿到端点也用不了你的免费额度。

## 免费额度说明

- Workers AI：10,000 Neurons/天，每天重置；32B 模型按神经元计费，够每天数百次中等长度对话。
- 用尽后 App 自动切回 Pollinations / AI Horde 公共通道，对话不会中断。
- 想更高并发：多部署几个（不同 Cloudflare 账号）加入通道池轮换。

---

技术细节与自托管（有 GPU 时）见 https://github.com/Fnhiq23/agi-engine-deepseek-base
