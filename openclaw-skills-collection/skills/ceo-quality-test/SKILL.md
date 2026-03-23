# CEO Agent - 质量保证与测试流程

## 🎯 核心原则

**发布前必须测试！必须测试！必须测试！**

---

## 📋 强制测试流程

### 阶段 1：代码完成后（发布前）

**必须执行的测试：**

#### 1. 语法检查
```bash
# Python 语法检查
python -m py_compile main.py
python -m py_compile ui/main_window.py
python -m py_compile ui/alarm_widget.py
python -m py_compile ui/chart_widget.py
python -m py_compile ui/config_widget.py
```

#### 2. 导入测试
```bash
# 测试所有模块能否正常导入
python -c "from ui.main_window import MainWindow; print('OK')"
python -c "from ui.alarm_widget import AlarmManager; print('OK')"
python -c "from ui.chart_widget import RealTimeChartWidget; print('OK')"
python -c "from ui.config_widget import DeviceConfigManager; print('OK')"
```

#### 3. 启动测试
```bash
# 测试程序能否启动
python main.py
# 等待 5 秒，检查是否报错
```

#### 4. 功能测试清单

| 功能 | 测试内容 | 状态 |
|------|---------|------|
| 主窗口 | 能否正常显示 | ⬜ |
| 标签页 | 所有标签页能否切换 | ⬜ |
| 设备管理 | 扫描按钮能否点击 | ⬜ |
| 数据监控 | 数据表格能否显示 | ⬜ |
| 采集配置 | 添加寄存器能否工作 | ⬜ |
| 报警管理 | 报警控件能否加载 | ⬜ |
| 图表监控 | 图表控件能否显示 | ⬜ |
| 日志 | 日志能否正常记录 | ⬜ |

---

### 阶段 2：打包前

**必须检查：**

#### 1. 关闭所有 Python 进程
```bash
# 确保没有 Python 进程占用 EXE
Get-Process python -ErrorAction SilentlyContinue | Stop-Process -Force
```

#### 2. 清理旧的打包文件
```bash
# 删除旧的 dist 和 build 目录
Remove-Item "dist" -Recurse -Force
Remove-Item "build" -Recurse -Force
```

#### 3. 执行打包
```bash
pyinstaller --onefile --windowed --name "ModbusMasterPro" --add-data "config;config" --add-data "ui;ui" --add-data "core;core" --add-data "utils;utils" main.py
```

#### 4. 验证 EXE
```bash
# 检查 EXE 是否生成
Test-Path "dist\ModbusMasterPro.exe"
# 检查文件大小
Get-Item "dist\ModbusMasterPro.exe" | Select-Object Name, Length
```

---

### 阶段 3：打包后

**必须测试：**

#### 1. EXE 启动测试
```bash
# 启动 EXE
Start-Process "dist\ModbusMasterPro.exe"
# 等待 10 秒
# 检查程序是否正常运行
```

#### 2. 功能验证
- [ ] EXE 能否正常启动
- [ ] 界面是否完整显示
- [ ] 所有按钮能否点击
- [ ] 数据能否正常显示
- [ ] 没有报错弹窗

---

## ⚠️ 禁止行为

### 绝对禁止

1. ❌ **不测试就发布**
   - 错误：代码写完直接让用户使用
   - 正确：测试通过后才给用户

2. ❌ **让用户当测试员**
   - 错误："你打开看看有没有问题"
   - 正确："我已经测试过了，可以正常使用"

3. ❌ **只测试部分功能**
   - 错误：只测试启动，不测试功能
   - 正确：完整测试所有功能

4. ❌ **不检查错误日志**
   - 错误：不查看日志文件
   - 正确：每次测试后检查日志

---

## 📊 测试报告模板

### 发布前测试报告

```
📋 测试报告
============
项目：Modbus Master Pro
测试时间：2026-03-22 16:00
测试人员：CEO Agent

✅ 语法检查
- main.py: 通过
- ui/main_window.py: 通过
- ui/alarm_widget.py: 通过
- ui/chart_widget.py: 通过
- ui/config_widget.py: 通过

✅ 导入测试
- MainWindow: 通过
- AlarmManager: 通过
- RealTimeChartWidget: 通过
- DeviceConfigManager: 通过

✅ 启动测试
- 程序启动：成功
- 主窗口显示：成功
- 无报错：成功

✅ 功能测试
- 设备管理标签页：正常
- 数据监控标签页：正常
- 采集配置标签页：正常
- 报警管理标签页：正常
- 图表监控标签页：正常
- 日志标签页：正常

✅ 打包测试
- EXE 生成：成功
- EXE 大小：38.1MB
- EXE 启动：成功

📦 发布状态：✅ 可以发布
```

---

## 🎯 执行保证

### 技术保证

1. **测试脚本自动化**
   ```bash
   # 创建测试脚本 test_all.ps1
   # 一键执行所有测试
   ```

2. **测试清单强制检查**
   - 每项测试必须打勾
   - 全部通过才能发布

3. **错误日志自动检查**
   - 测试后自动读取日志
   - 有 ERROR 立即报警

### 监督机制

1. **用户可随时询问**
   - "测试过了吗？"
   - "测试报告呢？"
   - "哪些功能测试了？"

2. **主动提供测试报告**
   - 发布前自动提供
   - 包含所有测试项
   - 明确通过/失败

3. **失败立即修复**
   - 测试失败不发布
   - 立即修复
   - 重新测试

---

## 📝 下次任务执行流程

### 收到开发任务后

```
1. 开发完成
   ↓
2. 执行语法检查 ✅
   ↓
3. 执行导入测试 ✅
   ↓
4. 执行启动测试 ✅
   ↓
5. 执行功能测试 ✅
   ↓
6. 生成测试报告 ✅
   ↓
7. 用户验收测试
   ↓
8. 打包 EXE
   ↓
9. 测试 EXE
   ↓
10. 交付用户
```

---

## ✅ 承诺

**我承诺：**

1. ✅ 发布前必须完成所有测试
2. ✅ 主动提供测试报告
3. ✅ 不让用户当测试员
4. ✅ 测试失败不发布
5. ✅ 接受用户监督

---

**请监督执行！下次任务我会严格执行这个测试流程！** 🙏
