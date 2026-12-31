# Humanizer（去 AI 味）— Codex 技能包

去除文本中的 AI 写作痕迹，让文字更像人写的。基于 Wikipedia「Signs of AI writing」（WikiProject AI Cleanup）整理，共覆盖 24 类 AI 写作特征。

## 安装到 Codex

把本目录（`humanizer`）整个放进 Codex 的技能目录即可：

```bash
# 方案一：放到全局技能目录（所有项目可用）
cp -R humanizer ~/.codex/skills/

# 方案二：只给某个项目用
cp -R humanizer <项目路径>/.codex/skills/
```

然后在 `~/.codex/config.toml` 里注册这个技能（`[[skills.config]]` 段落加一条）：

```toml
[[skills.config]]
path = "/Users/<你的用户名>/.codex/skills/humanizer/SKILL.md"
```

## 使用

在 Codex 里用中文或英文触发：

```
把这段 AI 生成的文章改得更自然
去掉这段文字里明显的 AI 写作痕迹
用口语化的方式重写这段内容
```

或英文：

```
Rewrite this AI-generated text to sound more human
Remove the robotic tone from this paragraph
```

## 覆盖的 24 类 AI 写作特征

**内容层**：意义拔高、知名度堆砌、-ing 肤浅分析、广告式语言、模糊归因、套路化"挑战与展望"章节

**语言层**：AI 高频词、回避系动词（is/are）、否定排比、三段式、同义反复、虚假区间

**风格层**：破折号滥用、加粗滥用、行内标题列表、标题全大写、emoji 装饰、弯引号

**沟通层**：聊天式客套、知识截止声明、谄媚语气

**填充与模糊**：填充短语、过度修饰、泛泛的积极结论

## 目录结构

```
humanizer/
├── SKILL.md    # 核心指令（frontmatter + 24 类特征 + 改写示例）
└── README.md   # 本文件
```

## 许可

MIT
