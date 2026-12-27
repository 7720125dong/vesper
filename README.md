# Vesper · 解压放松小游戏（聊天机器人）

单文件网页版聊天机器人，配套「解压放松小游戏」使用。纯前端 HTML/CSS/JS，无需构建、无框架依赖，双击 `index.html` 即可运行。

## 特性

- **单文件自包含**：`index.html` 一个文件就是完整应用，方便分发与内嵌
- **本地优先**：知识库（14 个库）内置在前端，离线也能命中回复，不联网可用
- **联网增强**：通过中转接口调用多模型队列（Cloudflare Workers AI 等），一条失败自动切下一条
- **教学入库**：聊天中产生的教学条目可推到云端知识库，所有人下次共享命中
- **多平台接口**：硅基流动 / ModelScope / 千帆 / 通义 / 火山方舟 / OpenRouter / 自定义 OpenAI 兼容接口
- **适配手机**：响应式布局，iOS Safari、安卓浏览器均可

## 目录

```
index.html                主程序（单文件应用）
knowledge.json            知识库初始数据（14 个库：情绪 / 主题 / 社交）
cf-proxy.js               本机中转（Node，可选，用于本地直连 Workers AI）
cf-config.example.json    中转配置模板（复制成 cf-config.json 再填自己的值）
supabase/ai-proxy.ts      Supabase Edge Function 中转（多模型队列 + 失败切换）
推送教学到云端.py          批量把教学条目合并进云端知识库
启动中转-Mac.command      一键启动本机中转（macOS）
启动中转-Windows.bat      一键启动本机中转（Windows）
手机AI设置说明.txt         手机端配置与排错指南
Cloudflare接入说明.txt     Cloudflare Workers AI 接入步骤
```

## 快速开始

1. 直接用浏览器打开 `index.html`。默认走中转模式，开箱即用，不需要填任何密钥。
2. 想换自己的模型：左侧 ☰ →「接口设置」→ 选平台 → 粘贴自己的 API Key。密钥只保存在本机浏览器 localStorage，不上传任何地方。
3. 想用本机中转（离线环境 / 自己的 CF 账号）：
   ```bash
   cp cf-config.example.json cf-config.json   # 填入 accountId 与 token
   node cf-proxy.js                            # 或双击启动中转脚本
   ```
   然后页面「接口设置」里平台选「本机中转」。

## 安全说明

本仓库**不含任何密钥**。

- 模型 API Key：使用者在自己浏览器里填写，存 localStorage，不进代码
- 知识库写入密钥：不进代码，只在需要推教学时由使用者临时填入
- Cloudflare 令牌：`cf-config.json` 已被 `.gitignore` 排除，仓库只提供模板

所有密钥相关请求都建议走中转后端（`supabase/ai-proxy.ts`），前端只保留接口地址。

## 许可

代码可自由用于本地个人使用。排行榜、云端知识库等依赖后端的部分需自行搭建。
