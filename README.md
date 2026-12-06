<p align="center"><a href="https://daluobo.cc.cd"><img src="./assets/daluobo-logo.png" alt="大萝卜 Logo" width="96" height="96" /></a></p>

# 大萝卜 API · OpenAI 兼容模型中转站

[Русский](https://github.com/ElilmA/daluobo-api-examples/blob/main/README.ru.md) · [中文](#大萝卜-api--openai-兼容模型中转站) · [Current models & prices](https://daluobo.cc.cd/pricing)

大萝卜 API 是**独立的第三方 API 服务**，不是 OpenAI、DeepSeek 或其他模型厂商的官方余额，也不是 ChatGPT/Claude 订阅。一个站内 API Key 可调用当前已启用的模型；模型、价格和支持的接口可能调整，请以[实时价格页](https://daluobo.cc.cd/pricing)为准。

[官网](https://daluobo.cc.cd) · [实时模型与价格](https://daluobo.cc.cd/pricing) · [可运行的 Python / Node.js / curl 示例](https://github.com/ElilmA/daluobo-api-examples) · [俄语接入指南](https://github.com/ElilmA/daluobo-api-examples/blob/main/README.ru.md)

## 当前能用什么

截至 2026-12-06，公开价格接口展示 GPT、DeepSeek、GLM、Kimi 和部分图像模型。示例模型 `deepseek-v4.1-flash`、`gpt-6.2-astra` 与单独标注的 `deepseek-v4.1-flash-uncensored` 均在当日列表中。**不要把未出现在实时价格页的旧型号视为可用**；`uncensored` 标记也不适用于其他模型。

## 5 分钟接入

1. [注册](https://daluobo.cc.cd/sign-up)并在控制台创建 API Key。
2. 从[实时价格页](https://daluobo.cc.cd/pricing)选择当前启用的模型。
3. 使用 OpenAI 兼容的 Chat Completions 接口做一个小请求：

```bash
curl https://api.daluobo.cc.cd/v1/chat/completions \
  -H "Authorization: Bearer $DALUOBO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"你好"}]}'
```

Python、Node.js 与 `.env` 用法见[接入示例仓库](https://github.com/ElilmA/daluobo-api-examples)。把 Key 放在环境变量中，不要提交到公开仓库。其他客户端即使支持自定义 `base_url`，仍需按所用模型和功能自行验证兼容性。

## 购买与兑换

站内充值/兑换弹窗提供 [Plati 10 USD 兑换码商品](https://plati.market/itm/dlb-api-balance-10-usd-instant-redemption-code/6489646)的购买按钮。取得兑换码后返回站内兑换，再创建 API Key。付款方式与最终金额以平台结账页为准。

**俄罗斯方向：**Plati.Market 可能引导买家前往 Plati.me；商品 6489646 在 Plati.me 的准入和可购买性尚未核实。请先确认结账页确实可用，再付款。当前尚未完成真实付款→自动发码→站内兑换的端到端验收。

## 费用与使用边界

- 模型价格与计费单位以[实时价格页](https://daluobo.cc.cd/pricing)为准；本 README 不固定写入折扣百分比或已下架型号。
- 本站余额只用于大萝卜 API，不会充值到模型厂商官方账户。
- 若需流式、工具调用、图像或某个特定客户端，请先核对该模型的接口并做小量测试，不把 OpenAI 兼容理解为所有厂商扩展能力完全相同。
- 遇到 401 请检查 Key；遇到模型不可用，请先核对实时模型列表与当前余额。公开求助时不要粘贴 Key、密码或付款资料。

项目基于 [NewAPI](https://github.com/QuantumNous/new-api) 进行服务搭建。