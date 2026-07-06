# AGENTS.md

## 项目概览
派对游戏大全 - 纯前端单页 HTML 应用，包含六个经典派对游戏。

## 游戏列表
1. **你比划我猜** - 经典比划猜词，3195+词库，支持单人/双队对战
2. **猜词接力** - 猜到就接力比划，节奏更快
3. **谁是卧底** - 200+相似词对，完整查词-讨论-投票-揭示流程
4. **海龟汤** - 水平思考推理，汤面+汤底，支持汤主/玩家双视角
5. **真心话大冒险** - 3级刺激度，120道题库+自定义题目，转盘选人
6. **数字炸弹** - 范围缩窄猜数，1-50/100/200可选，踩中炸弹接受惩罚

## 技术栈
- 纯 HTML + CSS + JavaScript（无框架、无构建）
- 模板：native-static
- 运行：Python http.server
- 端口：5000（从 DEPLOY_RUN_PORT 读取）

## 目录结构
- `index.html` - 唯一源文件（CSS + HTML + JS 全部内联）
- `assets/` - 原始 HTML 备份
- `.coze` - 项目配置

## 代码结构（index.html）
- `<style>` 内联CSS：基础变量 → 页面布局 → 游戏组件 → 动画 → 海龟汤 → 真心话大冒险 → 数字炸弹 → 深色模式
- `<body>` HTML：大厅页 → 各游戏设置页 → 各游戏页 → 结算页 → 倒计时遮罩
- `<script>` JS：词库(WORD_BANK) → 卧底词对(UC_PAIRS) → 海龟汤题库(TURTLE_SOUPS) → 真心话题库(TOD_QUESTIONS) → 音效(SoundFX) → 工具函数 → 各游戏逻辑 → 初始化

## 开发命令
- 启动：`python3 -m http.server ${DEPLOY_RUN_PORT} --bind 0.0.0.0`
- 无构建步骤、无依赖安装

## 代码风格
- 全部内联在 index.html
- CSS 变量统一管理色彩（--primary, --accent, --bg 等）
- JS 使用全局对象管理各游戏状态（GS/RS/UC/TS/TOD/BOMB）
- 深色模式通过 body.dark-mode + CSS 变量覆盖实现
