# 凭证与 API 速查

以位置说明为主，不贴密钥原文。

## 本机 API / 端口

| 服务 | 端口 / 地址 | 备注 |
|---|---|---|
| 心曜口播 API | http://127.0.0.1:3003/api/ip-agent/v1 | token 在 E:\xyaikb001\data\userData\spoken-api-token |
| 心曜后台 | 3002 | 用户管理后台 |
| 心曜 user-server | 39.106.36.204:3001 | 远端部署，/admin1、/api1 |
| insprira 工作台 | http://127.0.0.1:8080 | 必配 REDFOX_API_KEY / LLM_API_KEY / KB_ENCRYPTION_KEY |
| qwen Strata | http://127.0.0.1:8085 | Qwen4-35B-A3B Compact |
| 小V猫 MCP | 3199 | 发布 / 店铺监控模块 |
| 魔云腾设备 | 192.168.31.74:5001（及 5012 / 5010 / 5011） | 小红书养号自动化 |

## 凭证位置

| 凭证 | 位置 |
|---|---|
| 微信 3 组 APPID + SECRET | D:\OneDrive\公众号\aws.env（wx47b1c05c1746b253 / wxa8d09f9c139859d3 / wx14cc8966cb3f2f95） |
| DeepSeek / 智谱 / GEMINI | ~/.dsh/.credentials.yaml |
| RedFox API key | D:\projects\insprira .env |
| 火山方舟（魔云腾） | ark.cn-beijing.volces.com/api/v3，doubao-seed-1-8，卡密 + remaining_days |
| wechat-cli 密钥库 | ~/.wechat-cli/all_keys.json（332 blob / HMAC 20/20） |
| CHT dashboard 凭据 | ~/.cht-ops（chinahikings.com，2026-12-21，标注 KEEP PRIVATE） |
| 小红书获客数据库 | AppData\Local\XhsLeads\data\xhs.db |

## CLI 入口（PATH）

| CLI | 入口 |
|---|---|
| codex | AppData\Local\Programs\OpenAI\Codex\bin\codex.exe |
| hermes | ~/.local\bin\hermes.cmd（VERSION 0.21.7） |
| Antigravity CLI | AppData\Local\agy\bin |
| redfinger | redfinger\bin |
| git | D:\Git\bin\git.exe（D:\Git\cmd\git.exe 也存在） |

## MCP 注册（~/.config/alma/mcp.json）

1. vcat MCP：http://127.0.0.1:3199/mcp + Bearer token
2. huwai_memory：stdio 包装 → D:\OneDrive\Codex\integrations\huwai-mem0
3. dsh-baton：~/.dsh-baton\app\src\server.mjs（默认模型 deepseek-account/deepseek-flash，codex-timeout 3600s）