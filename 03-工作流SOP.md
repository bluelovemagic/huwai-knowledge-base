# 工作流 SOP

各内容生产流水线与发布链路。

## 公众号周更体系

- 结构："一个目的地一个合集"，每系列 1 篇产品总介绍 + 6 篇攻略（共 7 篇）
- 流水线：选题 → 初稿 → stop-slop → Humanizer 去 AI 味 → 审稿 → ryan-westudio 排版 → 配图 → 草稿箱（不群发）
- 交付归档在 `D:\OneDrive\公众号更新\<日期>`
- 凭证：3 组微信 APPID + APPSECRET 在 `公众号\aws.env`

## 小红书图文直出

- 按线路 + 价格组织（贡嘎 / 党岭 / 勒多曼因 / 雨崩等）
- image2 生图直出
- 价格表图文（川西小团价格表按月份分档）
- 养号自动化：魔云腾（设备 5001–5012，关键词"雨崩徒步""川西旅游推荐"）

## 抖音双批次

- 早间 / 晚间双时段内容批次
- 配套 `D:\OneDrive\抖音自动运营\outputs` 每日内容准备目录
- 口播生产链路（心曜 API）：/health → /library（音色 / 形象 / 字幕模板 / 封面模板 / BGM）→ /jobs 提交 → statusUrl 轮询 → downloads 下载
- 任务 action：script / rewrite / review / voice（IndexTTS2）/ avatar（HeyGem V2）/ produce / edit（剪气口 / 绿幕 / 画中画）/ metadata / subtitles / bgm / cover
- 视频混剪：素材目录 Z:\雨崩素材\1，固定开场 / 中段 / 收尾三段式，口播人物缩成右下角圆形小窗（20%）

## 发布链路（小V猫 MCP）

- 小V猫 MCP 端口 3199，发布 / 店铺监控模块
- 发布批次记录在 `D:\OneDrive\新媒体发布助手\runs\`
- new-media-publisher 技能依赖小V猫 MCP 发布抖音 / 小红书

## 同业分销

- 同业转发海报 / 报价体系（勒多曼因反穿 / 华尖山 / 卡瓦格博之心 / 结斯沟等，含二维码海报）

## 销售 CRM

- PHP CRM：booking.php / commission.php / cron-lead-reminders.php / capture-data.php
- 配套 D:\OneDrive 根部 crm-*.js 部署脚本

## 微信私域

- wechat-cli 提取工程：332 blob / HMAC 20/20 通过，写入 ~/.wechat-cli/all_keys.json
- 销售话术复盘：60 会话（13 私聊 / 46 群），报价咨询关键词采集与销售群文案样本