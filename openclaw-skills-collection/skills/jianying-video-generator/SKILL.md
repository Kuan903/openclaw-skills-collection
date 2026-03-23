---
name: jianying-video-generator
version: 2.0.0
description: 剪映视频生成全流程自动化 - 分镜图生成 + 质量验证 + 视频合成
metadata:
  openclaw:
    optional_env:
      - DASHSCOPE_API_KEY
    network:
      - dashscope.aliyuncs.com
    tags:
      - video
      - jianying
      - 剪映
      - 通义万相
      - wanx
      - ffmpeg
      - quality-check
---

# 剪映视频生成全流程技能 v2

## 🎯 能力说明

本技能实现短视频全流程自动化生成，**带图片质量验证机制**。

### 核心流程
```
文案 → 分镜图生成 → 质量验证 (人脸/模糊/亮度) → 不合格自动重试 → 视频合成 → 交付
```

### 质量验证指标

| 指标 | 阈值 | 说明 |
|------|------|------|
| **人脸检测** | ≤3 张 | 过多可能变形 |
| **人脸大小** | >1% 画面 | 太小可能模糊 |
| **人脸位置** | 不被边缘裁剪 | 完整显示 |
| **模糊度** | Laplacian >100 | 越高越清晰 |
| **亮度** | 40-230 | 避免过暗/过曝 |
| **对比度** | >40 | 避免灰蒙蒙 |
| **分辨率** | ≥720x720 | 最低要求 |

### 质量评分
- **≥70**: 优秀 ✅
- **50-69**: 良好 ✅
- **30-49**: 合格 ⚠️
- **<30**: 不合格 ❌ 自动重新生成

---

## 📁 文件结构

```
C:\Users\ldk\.openclaw\workspace_tupian\
├── validate_image_quality.py    # 图片质量验证
├── generate_ai_employee_video_v2.py  # 分镜图生成 (带重试)
├── ai-employee-video/           # 输出目录
│   ├── scene1_messages.png
│   ├── scene2_ai_working.png
│   ├── scene3_data_stats.png
│   ├── scene4_competitor.png
│   └── output.mp4
└── merge_video.py               # FFmpeg 合成
```

---

## 🚀 使用流程

### 步骤 1：接收文案
用户提供视频文案或主题。

### 步骤 2：生成并验证分镜图
```python
# 自动执行
python generate_ai_employee_video_v2.py

# 每生成一张图片立即验证
# 不合格自动重试 (最多 3 次)
```

### 步骤 3：质量扫描
```bash
# 扫描所有图片
python validate_image_quality.py scan <输出目录>

# 输出详细报告
# ✅ scene1.png - 85/100 (优秀)
# ❌ scene2.png - 25/100 (不合格) - 4 张人脸变形
```

### 步骤 4：合成视频
```python
# 仅当所有图片合格时合成
python merge_video.py
```

### 步骤 5：交付
输出 MP4 文件，告知用户剪映加音乐。

---

## 📝 示例文案

### 示例 1：AI 员工宣传
```
"还在手动回消息？我的 AI 员工 24 小时在线，
一天处理 3000+ 咨询，工资只要电费钱！
你的同行已经用上了，你还在等什么？
#AI 智能体 #自动化办公"
```

**分镜设计：**
1. 手机消息爆炸（无人脸）
2. AI 客服工作（3D 渲染）
3. 数据统计图表（信息图）
4. 成功商务场景（远景建筑）

---

## 🔧 技术细节

### 通义万相 API
- **Base URL:** `https://dashscope.aliyuncs.com/`
- **模型:** `wanx-v1`
- **尺寸:** `720*1280` (9:16 竖屏) 或 `1280*720` (16:9 横屏)
- **速度:** 3-5 秒/张

### 质量验证脚本
```python
# 使用 OpenCV 预训练模型
- haarcascade_frontalface_default.xml (人脸检测)
- Laplacian 方差 (模糊度)
- HSV 色彩空间 (饱和度)
- Canny 边缘检测 (复杂度)
```

### FFmpeg 参数
```bash
# 图片转视频，每图 6 秒
ffmpeg -loop 1 -i scene.png -t 6 -c:v libx264 scene.mp4

# 合并视频
ffmpeg -f concat -i playlist.txt -c:v libx264 output.mp4
```

---

## ⚠️ 避坑指南

### 1. 避免人脸变形
**错误提示词：** "多个商务人士竖起大拇指"
- ❌ 生成多人脸，容易变形

**正确提示词：** "现代公司大楼外观，金色阳光，成功氛围"
- ✅ 无人脸，用建筑表达成功

### 2. 避免模糊
**错误提示词：** 过于抽象的描述
- ❌ AI 难以理解，生成模糊图

**正确提示词：** 具体场景 + 风格 + 色调
- ✅ "手机屏幕特写，微信消息通知，蓝色冷色调，科技感"

### 3. 避免过暗/过曝
- 提示词中加入光线描述："阳光"、"灯光"、"自然光"
- 避免"深夜"、"黑暗"等极端描述

---

## 🎬 快速开始

**用户输入：** "做一个 AI 员工宣传视频，9:16 竖屏"

**自动执行：**
1. 分析文案，拆分成 4 个场景
2. 优化提示词（避免人脸变形）
3. 调用通义万相生成场景图
4. **每张图自动质量验证**
5. 不合格自动重试（换提示词）
6. 所有图合格后合成视频
7. 输出 MP4 + 质量报告

**完成！** 🎉

---

## 📚 相关文件

- 质量验证：`C:\Users\ldk\.openclaw\workspace_tupian\validate_image_quality.py`
- 分镜生成：`C:\Users\ldk\.openclaw\workspace_tupian\generate_ai_employee_video_v2.py`
- 视频合成：`C:\Users\ldk\.openclaw\workspace_tupian\merge_video.py`
- 剪映路径：`C:\Users\ldk\AppData\Local\JianyingPro\Apps\JianyingPro.exe`

---

## 🔄 版本历史

**v2.0.0** - 添加图片质量验证机制
- ✅ 人脸检测（避免变形）
- ✅ 模糊度检测（Laplacian）
- ✅ 亮度/对比度检查
- ✅ 自动重试不合格图片

**v1.0.0** - 基础功能
- ✅ 分镜图生成
- ✅ 视频合成
- ✅ 剪映集成

---

**技能状态：** ✅ 已就绪 (v2.0.0)
**最后更新：** 2026-03-23
