# home-assistant-ops 技能包

适用于支持 Agent Skills（SKILL.md 标准）的 AI 客户端，如 WorkBuddy / Chatbox / Claude 等。

## 安装方法

1. 解压本压缩包
2. 将 `home-assistant-ops` 整个文件夹放到客户端的技能目录：
   - 通用路径：`~/.claude/skills/home-assistant-ops/`
   - WorkBuddy：其技能目录（通常为 `~/.workbuddy/skills/` 或应用内的技能管理界面导入）
   - Chatbox：`~/Library/Application Support/xyz.chatboxapp.app/skills/`
3. 重启客户端或刷新技能列表

## 目录结构

```
home-assistant-ops/
  SKILL.md        # 技能定义（唯一必需文件）
```

## 内容说明

Home Assistant（冬瓜HAOS/HAOS 虚拟机）运维与部署专家技能，含：
- 实际环境事实（IP、端口、已装集成）
- 关键 API/文件操作通道与踩坑
- 6 个已完成项目的当前状态（公网访问、地图、音乐、仪表盘、Aqara Matter、HomeKit Bridge）
- 安全边界

> 注意：技能内的 IP、配对码等是用户特定环境信息，导入其他环境后需按实际情况修改。
