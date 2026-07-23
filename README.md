# 🌙 温馨睡前小故事 —— Coze 智能体

> 为孩子们生成温暖、安全、富有想象力的睡前故事，支持按年龄、主题、时长个性化定制。

---

## 📂 项目结构

`
睡前小故事智能体/
├── config/                         # 配置文件
│   ├── bot_config.yaml             # Bot基础配置 + 系统提示词 (temperature=0.3)
│   ├── user_variables.yaml         # 4项用户输入变量 (年龄/主题/时长/附加需求)
│   ├── global_variables.yaml       # 全局变量 (安全规则/生成参数/格式化配置)
│   ├── tts_config.yaml             # TTS慢速温柔语音 (语速0.75x)
│   ├── quick_buttons.yaml          # 前端4个快捷一键故事按钮
│   ├── knowledge_base_config.yaml  # 知识库导入配置
│   └── publish_config.yaml         # 发布配置 (记忆/简介/限制)
├── workflows/
│   └── main_workflow.yaml          # 5节点工作流 (意图→分支→生成→格式化→兜底)
├── knowledge_base/
│   ├── story_materials.md          # 故事素材库 (结构/角色/场景/安全词库)
│   └── example_stories.md          # 4篇示例故事 (覆盖各年龄段)
├── scripts/
│   └── automated_setup.py          # 全自动部署脚本
├── tests/
│   └── batch_test.py               # 批量合规性测试 (12个用例)
├── requirements.txt
└── README.md
`

---

## 🚀 快速开始

### 1. 安装依赖

`ash
pip install -r requirements.txt
`

### 2. 配置 API Key

`ash
# 方式一: 环境变量
export COZE_API_KEY="your_coze_api_key"
export COZE_WORKSPACE_ID="your_workspace_id"

# 方式二: 命令行参数
python scripts/automated_setup.py --api-key your_key --workspace-id your_id
`

### 3. 验证配置 (离线)

`ash
python scripts/automated_setup.py --config-only
`

### 4. 干跑验证

`ash
python scripts/automated_setup.py --dry-run
`

### 5. 全自动部署

`ash
python scripts/automated_setup.py
`

---

## 🎯 功能特性

| 模块 | 说明 |
|------|------|
| **系统提示词** | 5条核心原则 + 年龄分级规范 + 故事结构 + 禁止清单 |
| **模型参数** | temperature=0.3 低创造力，保证输出稳定安全 |
| **用户变量** | 年龄(4档) / 主题(7选) / 时长(4档) / 附加需求 |
| **工作流** | 意图识别→安全检查→分支分流→故事生成→格式化美化→兜底 |
| **TTS语音** | 慢速0.75x + 温柔女声 + 年龄适配语速 + 加长停顿 |
| **快捷按钮** | 4个预设故事按钮，一键触发生成 |
| **知识库** | 角色库 + 经典结构 + 示范故事 + 场景描写 + 安全词库 |
| **安全过滤** | 禁词检测 + 正则匹配 + 安全兜底故事自动替换 |
| **对话记忆** | 滑动窗口3轮 + 24小时过期 |
| **输出限制** | 最长2000字，流式逐句输出 |

---

## 🛡️ 安全合规

- 6类禁用词汇 + 8种正则匹配模式
- 所有故事结尾自动添加"入睡引导"
- 违规输入自动替换为安全兜底故事
- 批量测试覆盖12个场景（9正常 + 3安全）

---

## 🔗 技术栈

- **平台**: 扣子 Coze
- **模型**: 豆包 Doubao-Pro-32K
- **TTS**: 火山引擎 TTS
- **知识库**: 语义分块 + 混合检索
- **自动化**: Python + Coze REST API
