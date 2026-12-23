# 变电站运行规范 — Codex 技能包

江苏地区 10kV/35kV/110kV/220kV/500kV 变电运维规范技能。以《国家电网电力安全工作规程（变电部分）》及现场运行规程为依据，输出严谨、可落地的规程解读与实用文档，严禁杜撰规程条款、厂家参数与调度编号。

## 安装到 Codex

把 `substation-operation-rules` 目录整个放进 Codex 技能目录：

```bash
# 全局技能目录（所有项目可用）
cp -R substation-operation-rules ~/.codex/skills/

# 或只给某个项目用
cp -R substation-operation-rules <项目路径>/.codex/skills/
```

然后在 `~/.codex/config.toml` 里加入（若工具未自动扫描）：

```toml
[[skills.config]]
path = "/Users/<你的用户名>/.codex/skills/substation-operation-rules/SKILL.md"
enabled = true
```

重启 Codex 生效。

## 使用

```
编制一份 110kV 变电站交接班清单
帮我写倒闸操作票的填写规范与审核要点
出一套继电保护培训考题
```

## 目录结构

```
substation-operation-rules/
├── SKILL.md              # 核心指令（角色定位、规范清单、工作流程）
├── references/           # 分领域规程知识库（按需加载）
│   ├── liangpiao.md      # 两票管理
│   ├── daozha.md         # 倒闸操作与五防
│   ├── xunshi.md         # 设备巡视与缺陷分级
│   ├── jiaojieban.md     # 交接班制度
│   ├── shigu-chuzhi.md   # 异常与事故处置
│   ├── dingqi-gongzuo.md # 定期试验轮换
│   └── templates.md      # 模板汇总索引
└── assets/               # 现场格式模板（需输出整篇表单时套用）
    ├── 倒闸操作票模板.md
    ├── 变电站巡视卡模板.md
    ├── 事故处置卡模板.md
    ├── 交接班清单模板.md
    ├── 运行管理制度模板.md
    ├── 作业风险点辨识表.md
    └── 培训考题模板.md
```

## 许可

MIT
