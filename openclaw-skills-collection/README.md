# OpenClaw Skills Collection

OpenClaw 技能合集 - 视频生成/Agent 调度/质量验证等实用技能

## 📚 技能列表

### 🎬 视频生成类

| 技能 | 说明 |
|------|------|
| `jianying-video-generator` | 剪映视频生成全流程 - 分镜图生成 + 质量验证 + 视频合成 |

### 🤖 Agent 调度类

| 技能 | 说明 |
|------|------|
| `ceo-multi-agent` | 多 Agent 协同调度 |
| `ceo-skill-caller` | 技能调用指南 |
| `ceo-skill-guide` | CEO 技能总纲 |

### ✅ 质量验证类

| 技能 | 说明 |
|------|------|
| `ceo-quality-check-flow` | 多 Agent 质检流程 |
| `ceo-quality-test` | 质量测试流程 |
| `ceo-task-tracking` | 任务跟踪反馈 |

### 🔍 监控诊断类

| 技能 | 说明 |
|------|------|
| `agent-monitor` | Agent 监控 |
| `ceo-diagnosis-flow` | CEO 诊断流程 |

## 📦 安装方法

### 方法 1：手动安装

1. 下载并解压本仓库
2. 复制需要的技能文件夹到 OpenClaw 技能目录：
   ```bash
   # Windows
   cp -r skills/<技能名> ~/.openclaw/workspace/skills/
   
   # 或直接复制到工作区
   cp -r skills/<技能名> D:\.openclaw\workspace_CEO\skills\
   ```
3. 重启 Gateway：
   ```bash
   openclaw gateway restart
   ```

### 方法 2：Git 克隆

```bash
# 克隆整个技能合集
git clone https://github.com/<你的用户名>/openclaw-skills-collection.git

# 进入目录
cd openclaw-skills-collection

# 复制所有技能到 OpenClaw
cp -r skills/* ~/.openclaw/workspace/skills/

# 重启 Gateway
openclaw gateway restart
```

## 🚀 使用示例

### 视频生成技能

```
用户：帮我做一个 AI 员工宣传视频，9:16 竖屏

CEO → 调用 jianying-video-generator 技能
  1. 生成分镜图（通义万相）
  2. 质量验证（人脸/模糊/亮度检测）
  3. 自动重试不合格图片
  4. 视频合成（FFmpeg）
  5. 配音生成（TTS）
  6. 交付 MP4
```

### 多 Agent 质检流程

```
用户：开发一个功能，需要质检

CEO → 调用 ceo-quality-check-flow 技能
  1. 调用 kf 工程师开发
  2. 调用质检员测试
  3. Agent 间直接沟通修复
  4. 重新测试通过
  5. 交付用户
```

## 📝 技能说明

### jianying-video-generator

**功能：** 剪映视频生成全流程自动化

**核心能力：**
- ✅ 分镜图生成（通义万相 wanx-v1）
- ✅ 图片质量验证（人脸/模糊/亮度/对比度）
- ✅ 自动重试不合格图片
- ✅ 视频合成（FFmpeg）
- ✅ 配音生成（TTS）
- ✅ 音画合成

**使用场景：**
- 抖音/视频号短视频
- 口播类视频
- 故事类视频
- 产品展示视频

**文件结构：**
```
jianying-video-generator/
├── SKILL.md                    # 技能说明
├── generate_ai_employee_video_v2.py  # 分镜图生成
├── validate_image_quality.py   # 质量验证
├── merge_video.py              # 视频合成
└── add_voiceover.py            # 配音合成
```

### ceo-quality-check-flow

**功能：** 多 Agent 协同质检流程

**核心流程：**
```
任务完成 → 调用独立质检员 → 测试 → 发现问题 → 直接@kf 工程师修复 → 重新测试 → 通过 → CEO 汇总报告
```

**关键原则：**
- Agent 之间直接沟通，不通过 CEO 中转
- CEO 只负责协调和最终汇总
- 所有开发任务必须经过独立质检
- 质检不通过不交付

## 🔄 更新日志

### v1.0.0 (2026-03-24)
- ✅ 初始版本
- ✅ 添加 9 个实用技能
- ✅ 视频生成全流程技能
- ✅ 多 Agent 质检流程
- ✅ 质量验证机制

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📞 支持

如有问题，请提交 Issue 或联系作者。

---

**Happy Coding! 🚀**
