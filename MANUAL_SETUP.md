# ============================================================
# Coze 睡前小故事智能体 - 手动配置指南
# 配合 Coze Web 控制台使用
# ============================================================
#
# Bot ID: 7665543709290889262
# 控制台: https://www.coze.cn/space/7665322512024076339/bot/7665543709290889262

---

## 步骤 1: 设置系统提示词

打开 Bot 编辑器 → 左侧「人设与回复逻辑」→ 在文本框中粘贴以下内容：

[内容见 config/bot_config.yaml 中 system_prompt 字段]

---

## 步骤 2: 设置模型参数

在人设页面底部「模型设置」：
- 模型: 豆包 Pro 32K
- 温度 (Temperature): 0.3
- 最大回复长度: 2048

---

## 步骤 3: 创建用户变量

点击「变量」标签 → 添加变量：

| 变量名 | 类型 | 必填 | 默认值 | 选项 |
|--------|------|------|--------|------|
| child_age | 枚举 | 是 | 5-6 | 3-4岁/5-6岁/7-8岁/9岁以上 |
| story_theme | 枚举 | 是 | animals | 动物/自然/友谊/勇气/家庭/梦境/随机 |
| story_length | 枚举 | 是 | medium | 短篇/中篇/长篇/智能匹配 |
| extra_requirements | 字符串 | 否 | (空) | - |

[详细选项见 config/user_variables.yaml]

---

## 步骤 4: 创建快捷按钮

点击「快捷指令」→ 添加 4 个按钮：

[按钮配置见 config/quick_buttons.yaml]

---

## 步骤 5: 导入知识库

点击「知识库」→ 创建知识库「睡前故事素材库」→ 上传文档：
- knowledge_base/story_materials.md
- knowledge_base/example_stories.md

---

## 步骤 6: 配置 TTS 语音

[参数见 config/tts_config.yaml]
- 音色: 温柔女声
- 语速: 0.75x
- 句间停顿: 600ms

---

## 步骤 7: 发布配置

点击「发布」→ 发布到「Agent As API」渠道
- 对话记忆: 开启, 3轮滑动窗口
- 公开简介: [见 config/publish_config.yaml]
- 最大回复: 2000 字

---

## 验证

发布后，可以用以下命令测试：

python scripts/test_chat.py
