# Academic Paper Skills

智能论文写作助手技能集 - 用于 Claude Code 的学术写作工具

## 技能列表

### 1. academic-paper-strategist（论文策略规划）
**功能**：系统性学术论文战略规划框架

**适用场景**：
- 规划特定主题的学术论文
- 识别研究空白并评估原创性
- 开发优化的论文大纲
- 准备预印本平台投稿
- 理解平台要求和写作标准

**工作流程**：
1. **平台分析** - 确定目标期刊/平台，研究样例论文
2. **理论框架** - AI 驱动的文献检索和空白识别
3. **大纲优化** - 结构化设计和审稿人视角自评

**输出**：详细的、可供审阅的论文大纲

---

### 2. academic-paper-composer（论文撰写执行）
**功能**：从优化大纲到投稿就绪稿的系统性写作框架

**适用场景**：
- 根据详细大纲撰写论文
- 写作过程中的质量控制
- 保持各章节一致性
- 准备投稿就绪稿件
- 系统性执行已规划的论文

**输入**：优化的详细论文大纲（来自 academic-paper-strategist）

**输出**：完整的、投稿就绪的稿件

---

## 使用方法

这两个技能设计为**配套使用**：

1. **第一步**：使用 `academic-paper-strategist` 进行战略规划，生成优化大纲
2. **第二步**：使用 `academic-paper-composer` 根据大纲撰写完整论文

## 安装到 Claude Code

将这些技能文件复制到你的 Claude Code 技能目录：

```bash
# Windows
%USERPROFILE%\.config\agents\skills\

# macOS/Linux
~/.config/agents/skills/
```

目录结构：
```
skills/
├── academic-paper-strategist/
│   └── SKILL.md
└── academic-paper-composer/
    └── SKILL.md
```

## 作者

从个人 Claude Code 技能库导出

## 许可证

与原始技能相同的许可证
