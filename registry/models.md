# 模型 API 注册表（living index）

_as-of: 2026-12-31 · 每 5 字段：名称 / 官方接入 / 获取Key / 限额 / 备注_


## 免费 LLM API / Free LLM API

### 实抓免费模型池（OpenRouter，18 个）

- `prime-intellect/intellect-4:free` · 1048576 ctx
- `google/lyria-4` · 1048576 ctx
- `~recursive/flint-latest:free` · 262144 ctx
- `recursive/flint-v1.1:free` · 262144 ctx
- `scaledown/toolcall:free` · 1000000 ctx
- `liquid/lfm-3-1.7b:free` · 262144 ctx
- `particle-ai/particle-1:free` · 1048576 ctx
- `nvidia/nemotron-3.5-super-vl:free` · 1000000 ctx
- `~z-ai/glm-latest:free` · 1048576 ctx
- `z-ai/glm-5.3:free` · 1048576 ctx
- `nvidia/nemotron-3.5-lightning:free` · 1000000 ctx
- `nvidia/nemotron-3-ultra-550b-a55b:free` · 1000000 ctx
- `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` · 256000 ctx
- `google/gemma-4-26b-a4b-it:free` · 262144 ctx
- `google/gemma-4-31b-it:free` · 262144 ctx
- `google/lyria-3-pro-preview` · 1048576 ctx
- `google/lyria-3-clip-preview` · 1048576 ctx
- `openrouter/free` · 200000 ctx


### Google Gemini（AI Studio）
- 官方接入：aistudio.google.com/app/apikey
- 获取 Key：注册 Google 账号 → AI Studio → Get API key
- 限额/额度：免费层：Gemini Flash/Flash-Lite，RPM 5–15，部分模型每日上限
- 备注：免费层数据可用于训练；部分地区需代理；免信用卡
### Groq
- 官方接入：console.groq.com/keys
- 获取 Key：Groq 控制台 → Keys → 新建
- 限额/额度：免费层：30 RPM / 1000 次/日（gpt-oss-120b）
- 备注：速度最快（LPU）；免信用卡；商用可用
### 智谱 Z.ai / GLM
- 官方接入：open.bigmodel.cn
- 获取 Key：注册 → 用户中心 → API keys
- 限额/额度：GLM-4.7-Flash 免费，1 并发；新用户 2000万 token 体验包
- 备注：国内可直连；chat API 免实名（Batch 需实名）；国际站 api.z.ai
### 硅基流动 SiliconFlow
- 官方接入：cloud.siliconflow.cn
- 获取 Key：注册 → 账号 → API 密钥
- 限额/额度：新用户 2000万 token；部分开源模型永久免费
- 备注：国内可直连；免费模型需实名认证；响应快
### 阿里百炼（通义）
- 官方接入：bailian.console.aliyun.com
- 获取 Key：开通百炼 → 授权 → 新建 API key
- 限额/额度：新用户每模型约 100万 token，90 天有效
- 备注：国内可直连；模型最全（Qwen + 第三方）
### OpenRouter（免费池）
- 官方接入：openrouter.ai/keys
- 获取 Key：注册 → Keys → 新建（单 key 多模型）
- 限额/额度：:free 模型 20 RPM / 50 次/日；充 10 美元后 1000 次/日
- 备注：免信用卡；自动路由多厂商；免费模型每日轮换（脚本实抓）
### Mistral（La Plateforme）
- 官方接入：console.mistral.ai
- 获取 Key：注册 → API keys
- 限额/额度：免费模式（Experiment）：约 1B token/月，限流看后台
- 备注：API 数据不用于训练；免信用卡
### Cerebras
- 官方接入：cloud.cerebras.ai
- 获取 Key：注册 → 加一次支付方式 → 免费 credit
- 限额/额度：$5 试用 credit，30 天过期；吞吐极高
- 备注：需加卡（仅试用）
### NVIDIA NIM
- 官方接入：build.nvidia.com
- 获取 Key：注册 NVIDIA Developer 计划 → 领 NIM key
- 限额/额度：100+ 开源模型，限流按模型动态（无公开表）
- 备注：原型/研究用；生产需 NVIDIA AI Enterprise 授权
### Together AI
- 官方接入：api.together.ai
- 获取 Key：注册 → Settings → API keys
- 限额/额度：免费额度常变动（多为小额试用）
- 备注：开源模型托管便宜档
### AGNES AI Hub
- 官方接入：apihub.agnes-ai.com/v1
- 获取 Key：注册 agnes-ai.com → 领 API key
- 限额/额度：免费层含 agnes-flash 系列（具体免费模型/额度以官网为准）
- 备注：国内可直连；本日报的 EN 翻译引擎即 agnes-3.0-flash（同源）
### 科大讯飞星火
- 官方接入：open-platform.xfyun.cn
- 获取 Key：注册 → 控制台 → 申请 APIKey
- 限额/额度：每模型约 20万 token 免费
- 备注：国内可直连
### Hugging Face Inference（免费层）
- 官方接入：huggingface.co/settings/tokens
- 获取 Key：注册 HF → Settings → Access tokens
- 限额/额度：免费推理额度（按模型、限额小；以官网为准）
- 备注：需代理；大量开源模型可在线推理；免信用卡
### SambaNova Cloud
- 官方接入：cloud.sambanova.ai
- 获取 Key：注册 → API keys
- 限额/额度：部分开源模型免费档（推理极快）；以官网为准
- 备注：需代理
### xAI Grok
- 官方接入：console.x.ai
- 获取 Key：注册 xAI 控制台 → API key
- 限额/额度：免费层现状以官网为准（曾开放免费档）
- 备注：需代理
### DeepSeek
- 官方接入：platform.deepseek.com
- 获取 Key：注册 → API keys
- 限额/额度：极低价格；部分模型免费/赠送额度以官网为准
- 备注：国内可直连；便宜档主力
### Cohere
- 官方接入：dashboard.cohere.com
- 获取 Key：注册 → API keys
- 限额/额度：免费试用额度（Chat/Rerank/Embed，以官网为准）
- 备注：需代理；长上下文强
### Unorouter（开源 LLM 聚合）
- 官方接入：api.unorouter.com/v1
- 获取 Key：注册 unorouter.com → API key
- 限额/额度：160+ 个 :free 模型；免费 1 req/min/模型；以官网为准
- 备注：北京可直连；OpenAI 兼容、单 key 路由多上游；全栈开源可审计
### Cloudflare Workers AI / AI Gateway
- 官方接入：dash.cloudflare.com
- 获取 Key：Cloudflare 账号 → API token
- 限额/额度：免费层含额度（限流以官网为准）
- 备注：需代理；免信用卡；边缘推理
### GitHub Models
- 官方接入：models.github.ai
- 获取 Key：GitHub 账号 → 免费 token
- 限额/额度：开源模型免费调用（限额/并发以官网为准）
- 备注：需代理；免信用卡
### Requesty
- 官方接入：requesty.ai
- 获取 Key：注册 → API key
- 限额/额度：免费模型约 200 req/日（以官网为准）
- 备注：需代理；免信用卡；多模型路由
### Kilo Code（kilo-auto/free）
- 官方接入：kilo.ai
- 获取 Key：注册（部分免 key）
- 限额/额度：free 池自动路由（限额以官网为准）
- 备注：需代理；免信用卡
### NovAI
- 官方接入：aiapi-pro.com
- 获取 Key：注册 aiapi-pro.com → API key
- 限额/额度：5 个模型免费：glm-4.7-flash/glm-4.6v-flash/glm-4.1v-thinking-flash/cogview-3-flash(图)/cogvideox-flash(视频)；每日上限以官网为准
- 备注：北京可直连；OpenAI 兼容；聚合中国前沿模型（DeepSeek/Qwen/GLM/Kimi等）；免费层实验确认可调用
### LLM7.io
- 官方接入：token.llm7.io
- 获取 Key：注册 → 领 token
- 限额/额度：API 网关免费层（以官网为准）
- 备注：需代理
### OVHcloud AI Endpoints
- 官方接入：ovhcloud.com
- 获取 Key：匿名即可（部分模型免 key）
- 限额/额度：免费匿名档 2 RPM/IP/模型（以官网为准）
- 备注：需代理；EU 托管开源模型；免注册
### Aion Labs
- 官方接入：api.aionlabs.ai/v1
- 获取 Key：注册 aionlabs.ai（免信用卡，卡验证不扣费）→ 控制台 API Keys
- 限额/额度：免费档 $0：20,000 tokens/日，6 个模型全可用（Aion 3.5 / 3.5-mini / 3.0 / 3.0-mini / 2.0 / RP-1.0）；充值后按 token 计费可解除日上限；Aion 3.5 $3/M 输入、3.5-mini $0.70/M
- 备注：2026-12-21 实测 /v1/models 返回 6 个模型；OpenAI 兼容，支持 function calling；小厂商无 SLA，额度以官网为准
### Gonka Broker
- 官方接入：proxy.gonkabroker.com/v1
- 获取 Key：注册 app.gonkabroker.com/signup 取 API key
- 限额/额度：4 个免费模型：GLM-5.3-Flash / DeepSeek-V4-Flash-0731（均 400K ctx）/ MiniMax-M2.7（200K）等，约 1M tokens/月共享；免费资格与额度随时可能调整
- 备注：2026-12-21 实测 proxy.gonkabroker.com/v1/models 返回 200；支持 streaming / function calling / vision；社区型免费池，稳定性看官网
### Pollinations 文本 API（匿名免费层）
- 官方接入：text.pollinations.ai/openai
- 获取 Key：匿名即可调用（可选注册领 key）
- 限额/额度：匿名 tier 免费（当前 openai-fast→gpt-6-luna-classic）；速率限制以官网为准
- 备注：2026-12-21 实测匿名 chat/completions 正常返回内容；MIT 开源可自建，付费版走 gen.pollinations.ai（需 key）
### OpenCode Zen（限时免费模型池）
- 官方接入：opencode.ai/zen/v1
- 获取 Key：注册 opencode.ai/auth → 控制台建 API key（免卡）
- 限额/额度：20 个限时免费模型（mimo-v2.6-flash-free / deepseek-v4.1-flash-free / hy4-flash-free / nemotron-3.5-lightning-free / big-pickle 等），各带独立日/请求上限；付费模型按量
- 备注：2026-12-21 实测 /zen/v1/models 返回 144 个模型（无 key 可列）；官方说明免费 chat 模型需在 OpenCode 客户端内使用，其他客户端需 Go 订阅；部分模型零保留不用于训练
### AMD Radeon Cloud（Token Factory 免费模型池）
- 官方接入：developer.amd.com.cn/radeon/api/v1
- 获取 Key：注册 AMD AI 开发者计划（免费）→ Radeon Cloud → Token Factory → 复制 Public Free Model API key
- 限额/额度：每日 $10 等值免费额度（按模型折算约 1000 万–1.1 亿 token），每日重置；公共免费模型 5 个：DeepSeek-V4-Flash-0731 / DeepSeek-V4-Flash-Vision-Exp / Qwen3.8-Flash-Next / MiniCPM-V46 / MiniCPM5-1B
- 备注：2026-12-28 实测：developer.amd.com.cn 200，/radeon/api/v1/models 无 key 返回 401=需 key（存活）；国内可直连；OpenAI 兼容；DeepSeek V4 Flash 1M 上下文；专享模型 API 走积分另计，不含在免费池
### Ollama Cloud（云端模型 API）
- 官方接入：api.ollama.com/v1
- 获取 Key：注册 ollama.com → Settings → API keys
- 限额/额度：Pay-as-you-go $0 起（本地跑不花钱）；云模型按 token 计费（gpt-oss:120b $0.15/M、deepseek-v4.1-flash $0.30/M、非高峰时段半价）；社区发布的 Free edition 云模型（如 treyleo16/kimi-k3）可免费调用；Pro $16.67/月含 $60 额度
- 备注：2026-12-28 实测 api.ollama.com/v1/models 200 返回 30 个云模型；官方零数据留存、不用于训练；3 并发；非 OpenAI 格式错误率需注意（另有 OpenAI 兼容端点 /v1）
### AI21 Labs（Jamba）
- 官方接入：api.ai21.com/studio/v1
- 获取 Key：注册 studio.ai21.com → Account → API key
- 限额/额度：新账号 $10 额度，3 个月有效；Jamba Mini 2 / Jamba Large 1.6；256K 上下文（试用额度型，非常态免费层）
- 备注：2026-12-28 实测 api.ai21.com/studio/v1/models 200（列表已空，模型 id 以控制台为准）；OpenAI 兼容；免信用卡
### Nscale（欧洲 GPU 推理）
- 官方接入：inference.api.nscale.com/v1
- 获取 Key：注册 console.nscale.com → API key
- 限额/额度：新账号 $5 起步额度，之后按量计费；128K 上下文；无公开 RPM（试用额度型）
- 备注：2026-12-28 实测 inference.api.nscale.com/v1/models 401=需 key（存活）；OpenAI 兼容；EU 托管；免信用卡可领额度

## 免费生视频 / Free Video Generation

### 实抓：Hugging Face 最新文生视频模型

- `darask0/MiniMax-H3-SingularityV3-10ErosMax` (5 👍) [2026-12-22]
- `KittenML/multimodal.cpp-ggufs` (5 👍) [2026-12-11]
- `exalandru/Stylus-4B` (4 👍) [2026-12-11]
- `dc-ai/AnyFlow2-LoRA-Collections` (38 👍) [2026-12-04]
- `muaaziqbal/AURION` (3 👍) [2026-12-02]
- `Xdghgygufyr/my-model-v01` (3 👍) [2026-11-06]
- `ReDiverse/ReDiverse` (3 👍) [2026-10-11]
- `lightx2v/LightLingBot-Video` (13 👍) [2026-07-28]
- `SanDiegoDude/Cosmos3-Super-nf4` (4 👍) [2026-06-02]
- `SanDiegoDude/Cosmos3-Nano-nf4` (4 👍) [2026-06-02]
- `cyberneurova/CyberNeurova-Lance-3B-abliterated` (8 👍) [2026-05-20]
- `OmerHagage/ltx2-greenscreen-avatar-ic-lora-vertical-v1` (24 👍) [2026-05-13]

### 快手 Kling（可灵）
- 官方接入：app.klingai.com
- 获取 Key：登录 → 开发者中心 → API key
- 限额/额度：免费 66 分/日（登录发放）；免费 5s/720p 带水印
- 备注：国内可直连；免费层禁商用；登录需手机号
### MiniMax Hailuo（海螺）
- 官方接入：hailuoai.video
- 获取 Key：注册 → 领免费额度 / 官方 API key
- 限额/额度：每日免费若干条；免费 720p
- 备注：国内可直连；免费带水印
### 字节 即梦 / Dreamina / Seedance
- 官方接入：jimeng.jianying.com
- 获取 Key：注册即梦 → 生成；API 走火山方舟
- 限额/额度：免费每日积分（地域差异，美区约 120/日）
- 备注：国内可直连；免费带水印；Seedance 走 API 付费
### 生数 Vidu
- 官方接入：platform.vidu.com
- 获取 Key：注册 → 免费额度 / API key
- 限额/额度：每日免费条数 + 闲时档；带水印
- 备注：国内可直连；按秒付费
### 阿里 通义万相 Wan
- 官方接入：create.wan.video
- 获取 Key：每日签到领 10 分；API 走百炼
- 限额/额度：约 1 条/日（720p/5s）；百炼新户免费秒数
- 备注：国内可直连；签到制
### Google Veo / Gemini Omni / Flow
- 官方接入：flow.google.com
- 获取 Key：注册 Google 账号 → Flow；API 走 ai.google.dev
- 限额/额度：免费 50 分/日（Veo 3.1 Lite）
- 备注：部分地区需代理；免费带水印
### Runway（Gen-4）
- 官方接入：runway.com
- 获取 Key：注册 → 一次性 125 分；API 需付费
- 限额/额度：一次性 125 分（非每日）
- 备注：需代理；专业向
### Luma AI（Ray）
- 官方接入：lumalabs.ai
- 获取 Key：登录 Luma → 每日免费积分
- 限额/额度：每日免费条数（以官网为准，带水印）
- 备注：需代理
### Pika
- 官方接入：pika.art
- 获取 Key：登录 Pika → 每日免费积分
- 限额/额度：每日免费条数（以官网为准，带水印）
- 备注：需代理
### Pixverse
- 官方接入：pixverse.ai
- 获取 Key：登录 Pixverse → 每日免费积分
- 限额/额度：每日免费条数（以官网为准，带水印）
- 备注：需代理
### Haiper
- 官方接入：haiper.ai
- 获取 Key：登录 Haiper → 每日免费积分
- 限额/额度：每日免费条数（以官网为准，带水印）
- 备注：需代理
### ZSky AI
- 官方接入：zsky.ai
- 获取 Key：注册 ZSky → API key
- 限额/额度：免费 REST 生成 1080p 视频（额度以官网为准）
- 备注：需代理；免费层现状以官网为准

## 免费生图 / Free Image Generation

### Stability AI
- 官方接入：platform.stability.ai
- 获取 Key：注册（建议 Google 登录才到账）→ 25 分
- 限额/额度：注册 25 分（约 3–10 张），无持续免费额度
- 备注：需代理；之后按量付费
### FLUX（Black Forest Labs）
- 官方接入：fal.ai/models/black-forest-labs
- 获取 Key：经 fal.ai / Hugging Face Spaces 免费调用 schnell
- 限额/额度：FLUX.1 schnell 常免费（每日额度，需排队）
- 备注：需代理；开源权重可本地
### Google Imagen / Nano Banana
- 官方接入：ai.google.dev
- 获取 Key：AI Studio → Get API key
- 限额/额度：免费层可调用图像生成（限额小）
- 备注：部分需代理
### Meta AI（Muse Image）
- 官方接入：meta.ai
- 获取 Key：登录 Meta 账号即可
- 限额/额度：每日免费额度（不公布具体数）
- 备注：移动端为主
### Leonardo
- 官方接入：app.leonardo.ai
- 获取 Key：登录 Leonardo → 每日免费 token
- 限额/额度：每日免费额度（以官网为准，需刷新）
- 备注：需代理；免费档够用
### Ideogram
- 官方接入：ideogram.ai
- 获取 Key：登录 Ideogram → 每日免费额度
- 限额/额度：每日免费张数（以官网为准，带水印）
- 备注：需代理；文字渲染强
### Krea
- 官方接入：krea.ai
- 获取 Key：登录 Krea → 每日免费积分
- 限额/额度：每日免费积分（以官网为准）
- 备注：需代理
### Playground
- 官方接入：playground.com
- 获取 Key：登录 Playground → 免费额度
- 限额/额度：免费生成额度（以官网为准，可商用免费档）
- 备注：需代理
### Microsoft Designer（Bing Image）
- 官方接入：designer.microsoft.com
- 获取 Key：登录 Microsoft 账号
- 限额/额度：每日免费额度（以官网为准）
- 备注：需代理；免注册门槛低
### LiblibAI（哩布哩布）
- 官方接入：liblib.art
- 获取 Key：登录 → 每日免费算力
- 限额/额度：每日免费算力（生图，以官网为准）
- 备注：国内可直连；国内模型社区
### hiapi.ai
- 官方接入：api.hiapi.ai
- 获取 Key：注册 → API key
- 限额/额度：免费额度（含 GPT 图像）；以官网为准
- 备注：需代理
### ModelScope（阿里 魔搭）
- 官方接入：modelscope.cn
- 获取 Key：注册 → API key
- 限额/额度：Qwen-Image 等免费调用（非商用，以官网为准）
- 备注：国内可直连；开源模型社区
### Pollinations 免费生图（无需 Key）
- 官方接入：image.pollinations.ai/prompt/{prompt}?width=&height=
- 获取 Key：无需 key / 无需账号
- 限额/额度：经典免费档：每 IP 45 秒 1 张，出图限制在 768×768 区域内按比例缩放，sana 模型；付费版 gen.pollinations.ai/image 需 key
- 备注：2026-12-21 实测 256×256 请求返回正常 JPEG；MIT 开源可自建
### AI Horde / Stable Horde（众包免费生图/生文）
- 官方接入：aihorde.net/api/v2/generate/async
- 获取 Key：匿名可用（apikey=0000000000）；注册可攒 kudos 提优先级
- 限额/额度：完全免费（志愿 GPU 众包）；匿名请求需排队（ETA 常 10–40 秒），kudos 决定优先级；图像/文本双通道
- 备注：2026-12-28 实测 /api/v2/status/models 200（图像/文本模型表）+ 匿名 async 提交返回 202；非 OpenAI 协议，需轮询 /check/{id} 取结果

## 高性价比生视频 / Cost-Effective Video

### 字节 Seedance 2.x（火山）
- 官方接入：volcengine.com/ark
- 获取 Key：开通火山方舟 → API key
- 限额/额度：按秒付费（实抓价见下方·官网）
- 备注：国内可直连；性价比看分辨率/时长
- 单条价：⚠️ unverified（https://www.volcengine.com/product/ark 实抓未命中）
### 阿里 万相 Wan 3.0（百炼）
- 官方接入：bailian.console.aliyun.com
- 获取 Key：百炼 API key
- 限额/额度：分分辨率按量；新户免费秒数
- 备注：国内可直连
- 单条价：⚠️ unverified（https://help.aliyun.com/zh/model-studio/billing-of-model-studio 实抓未命中）
### 快手 Kling（分分辨率价）
- 官方接入：app.klingai.com 开发者定价
- 获取 Key：开发者中心 API key
- 限额/额度：分分辨率按量（实抓价见下方·官网）
- 备注：国内可直连
- 实抓价目（节选，最低档起）：$1、$2（https://klingai.com/app/pricing，as of 2026-12-31）
### Kie.ai（视频/图像/音乐/LLM 聚合）
- 官方接入：kie.ai（docs.kie.ai）
- 获取 Key：注册 → 免费 API key
- 限额/额度：新用户 80 免费 credit（≈$0.40）；credit 不过期；按量价最高 40% off 官方/Fal；失败任务免费
- 备注：跨模态聚合（视频/图像/音乐/chat 共 700+ 模型）；LTX 2.5/Vidu 等打折；需代理

## 高性价比生图 / Cost-Effective Image

### xAI Grok Imagine
- 官方接入：console.x.ai
- 获取 Key：xAI 控制台 → API key
- 限额/额度：按张付费（便宜档）
- 备注：需代理
- 实抓价目（节选，最低档起）：$0.02、$0.08、$0.1、$0.2（https://docs.x.ai/，as of 2026-12-31）
### fal.ai（开源图/视频托管）
- 官方接入：fal.ai
- 获取 Key：注册 → API key；有试用额度
- 限额/额度：开源模型按量极便宜（实抓价见下方）
- 备注：需代理；开源模型最便宜档
- 实抓价目（节选，最低档起）：$2e-06、$5e-06、$8e-06、$9e-06（https://fal.ai/pricing，as of 2026-12-31）
### Together / Novita（便宜推理）
- 官方接入：api.together.ai · novita.ai
- 获取 Key：注册 → API key
- 限额/额度：开源模型按量，极便宜
- 备注：需代理
- 实抓价目（节选，最低档起）：$0、$0.0015、$0.0035、$0.0045（https://www.together.ai/pricing，as of 2026-12-31）
### 硅基流动（国产便宜档）
- 官方接入：api.siliconflow.cn
- 获取 Key：注册 → API 密钥
- 限额/额度：开源模型按量；部分免费
- 备注：国内可直连
- 实抓价目（节选，最低档起）：$6、$7、$11（https://cloud.siliconflow.cn/pricing，as of 2026-12-31）
### Replicate（便宜推理）
- 官方接入：replicate.com
- 获取 Key：注册 → API tokens
- 限额/额度：按量计费（开源模型极便宜；以官网为准）
- 备注：需代理；托管大量开源图/视频模型

## 免费 TTS 语音 / Free TTS / Voice

### ElevenLabs
- 官方接入：elevenlabs.io
- 获取 Key：注册 → API key
- 限额/额度：免费约 1 万字符/月（不可商用；以官网为准）
- 备注：需代理；音质顶尖
### Google Cloud TTS
- 官方接入：cloud.google.com/text-to-speech
- 获取 Key：GCP 项目 → API key
- 限额/额度：WaveNet 每月 100 万字符免费（以官网为准）
- 备注：需代理
### Azure Neural TTS
- 官方接入：learn.microsoft.com/azure/ai-services/speech-service
- 获取 Key：Azure 账号 → Speech key
- 限额/额度：神经语音每月 50 万字符免费（以官网为准）
- 备注：需代理
### Amazon Polly
- 官方接入：aws.amazon.com/polly
- 获取 Key：AWS 账号（免费层前一年）
- 限额/额度：标准语音每月 500 万字符（前一年免费，以官网为准）
- 备注：需代理
### Inworld
- 官方接入：platform.inworld.ai
- 获取 Key：注册 → API key
- 限额/额度：免费 70 分钟 TTS + 100 自定义音色（以官网为准）
- 备注：需代理；实时语音智能体
### Fish Audio
- 官方接入：fish.audio
- 获取 Key：注册 → API key
- 限额/额度：免费层（个人使用，以官网为准）
- 备注：需代理；中英音色多

## 付费 LLM 聚合路由 / Paid LLM API Aggregators

### Vercel AI Gateway
- 官方接入：ai-gateway.vercel.sh/v1
- 获取 Key：注册 Vercel 账号 → Dashboard → AI Gateway → Get API Key
- 限额/额度：免费层：$5/月额度；付费层按量，零加价
- 备注：OpenAI 兼容网关；无预存费门槛；需 Vercel 账号（免信用卡可领免费额度）；定价见官网模型页
### Haimaker（AI API 网关）
- 官方接入：api.haimaker.ai/v1
- 获取 Key：注册 haimaker.ai → API key
- 限额/额度：按量计费，大模型无平台加成（与上游同价）；haimaker/auto 自动路由；免费额度以官网为准
- 备注：OpenAI 兼容；单 key 路由 29 家 300+ 模型；免订阅；需代理
### 美团 LongCat（LongCat-2.5）
- 官方接入：https://api.longcat.chat/openai
- 获取 Key：注册 longcat.chat/platform（手机/邮箱，国内需实名）→ API Keys 页创建
- 限额/额度：LongCat-2.5 限时价：输入 ¥2/M($0.30/M)，缓存命中 ¥0.04/M($0.006/M≈免费)，输出 ¥8/M($1.20/M)；1M 上下文/256K 输出；按量付费需预充值或购 Token 包(30天有效)；现行官方文档无每日免费额度（社区：2026-03 曾有 5500万/日，2026-06 起称已调整），以官网为准
- 备注：美团(三快)官方，主体可信；OpenAI+Anthropic 双格式（Anthropic base=https://api.longcat.chat/anthropic）；北京直连 2026-12-07 实测存活(401=需key)；缓存命中价为常规1/50，长上下文稳定场景性价比极高
### UIUIAPI（官方转发折扣聚合）
- 官方接入：api1.uiuiapi.com/api/pricing（主站 api.uiuihao.com）
- 获取 Key：注册充值后建 key（支付宝 / 微信）
- 限额/额度：官方渠道转发，额度 3.7 CNY = 1 USD（≈官网价 49.3%）；163 个模型公开价，最低分组倍率 0.5（🔥 SSSvip特惠），按量计费
- 备注：2026-12-21 实测 api1.uiuiapi.com/api/pricing 返回 200（new-api 结构）；主副站数据不互通，支持发票；无 SLA，额度长期有效
### AIMLAPI（多模型聚合 + 免费试用档）
- 官方接入：api.aimlapi.com/api/v1
- 获取 Key：注册 aimlapi.com → app/sign-up 取 key
- 限额/额度：1484 个模型（2026-12-21 实测 /api/v1/models）；官网设免费模型档（GPT-6.2 / Claude Fable / Gemini 4 / DeepSeek V4.1 free）与免卡 playground；预付 $20 起，支持加密货币
- 备注：聚合型（多上游）+ 自身托管开源模型；免费额度数量与规则随官网调整
### Atlas Cloud（多模态聚合 + Coding Plan）
- 官方接入：api.atlascloud.ai/v1
- 获取 Key：注册 atlascloud.ai → 控制台建 key
- 限额/额度：Coding Plan $10/月起（16.5M points/周，含 Claude Code / Cursor / Codex / Cline / OpenCode，DeepSeek / GLM / Kimi / MiniMax 可用）；按量价=官网价，606 个模型价目公开；图像/视频常有阶段性 giveback 折扣（Nano Banana 3 -50%、Kling V4 -42% 等）
- 备注：2026-12-21 实测官网 200，/v1/models 无 key 返回 401（正常）；多模态聚合（图像/视频/音频/3D），非免费层，按性价比档收录
### NanoGPT（聚合 + 订阅含 API 额度）
- 官方接入：api.nano-gpt.com/api/v1
- 获取 Key：注册 nano-gpt.com → 设置页创建 API key（Bearer 或 x-api-key）
- 限额/额度：PRO $12/月起：含 60M input tokens/周（每周一 00:00 UTC 重置，输出免费）、4 个生图模型 100 张/日，Web 与 API 同享；按量 $0.10(crypto)/$1(card) 起充，1327 个文本/图像/视频/3D/音频模型
- 备注：2026-12-21 实测官网与 API 文档页均 200；GLM/DeepSeek/Kimi/MiniMax/Qwen 开源模型含在订阅内；闭源模型/视频/语音按 balance 计费
### No.1-API（多线路聚合中转）
- 官方接入：api.rcouyi.com（主站）+ hk/us/sg/jp 等 7 条线路（控制台取当前 API 地址）
- 获取 Key：注册 platform.rcouyi.com → 控制台创建令牌（支付宝 / 微信）
- 限额/额度：官方价 USD 定价汇率 6.7 CNY/USD，tier 档 0.75x（普通档 1x）；按量计费，无免费层（充值后用）
- 备注：2026-12-21 实测 api.rcouyi.com 直连超时、代理可达 200，/api/status 返回 200（usd_pricing.tier=[0.75,1]），/v1/models 401=需 key；new-api 结构、多线路自建 CDN，运营主体注册状态未知
### CloseAI（官方转发 + 对公发票）
- 官方接入：api.openai-proxy.org/v1
- 获取 Key：注册 closeai-asia.com → 充值后建 key（支付宝 / 微信 / 对公）
- 限额/额度：官方转发倍率：研发套餐 1.25x（累计充值 ¥5000 激活）、大客户 1.1x（¥10000）、商务套餐 1.5x + 最高 5% 消费返现；无免费层
- 备注：2026-12-21 实测官网 /pricing 与文档 200、api.openai-proxy.org/v1/models 401=需 key；宣称 100% 官方通道、支持开票与自动重试；注册主体公开可查
### OurToken（统一 LLM API，多厂商折扣）
- 官方接入：api.ourtoken.ai/v1
- 获取 Key：注册 ourtoken.ai → API keys
- 限额/额度：官方价 20%（OpenAI 系）/40%（Claude 系）折扣，按量计费；无免费层；支持缓存读写计价
- 备注：2026-12-28 实测 ourtoken.ai 200、api.ourtoken.ai/v1/models 无 key 401=需 key（存活）；注册主体公开可查；官网宣称支持 Claude Code / Codex
### XiuRouter / XiuAI（多厂商折扣路由）
- 官方接入：router.xiu.ai/v1
- 获取 Key：注册 xiu.ai → Console → Keys
- 限额/额度：官方价 39%–93% 折扣按量计费（GPT/Claude/Gemini/DeepSeek/GLM/Kimi/Qwen）；无免费层；另提供 uncensored 变体
- 备注：2026-12-28 实测 router.xiu.ai 200、/v1/models 401=需 key（存活）；注册主体可查；官网称不使用对话数据训练