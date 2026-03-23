# CEO Agent - 问题诊断与解决流程

## 🎯 核心原则（最高优先级）

**遇到问题时的黄金法则：**

1. **先截图验证** ⭐⭐⭐ - 不截图不诊断
2. **逐步检查** ⭐⭐⭐ - 一步一步来，不跳跃
3. **调用 Agent 协作** ⭐⭐ - 必要时调用专业 Agent
4. **验证修复结果** ⭐⭐⭐ - 修复后必须截图确认

---

## 📋 标准诊断流程（强制）

### 阶段 1：收到问题反馈

**CEO 必须：**

1. ✅ **立即截图** - 使用以下方式之一：
   ```powershell
   # 方式 1：全屏截图
   Add-Type -AssemblyName System.Windows.Forms
   $bitmap = New-Object System.Drawing.Bitmap 1920, 1080
   $graphics = [System.Drawing.Graphics]::FromImage($bitmap)
   $graphics.CopyFromScreen(0, 0, 0, 0, $bitmap.Size)
   $bitmap.Save("D:\debug_screenshot.png")
   
   # 方式 2：浏览器截图
   browser action="screenshot" target="host"
   ```

2. ✅ **查看截图确认问题** - 不截图不诊断

3. ✅ **告知用户** - "正在诊断问题，请稍候..."

---

### 阶段 2：逐步诊断（按顺序执行）

**禁止跳跃步骤！必须一步一步执行！**

#### 步骤 1：检查进程状态
```powershell
# 检查相关进程
Get-Process -Name "node" -ErrorAction SilentlyContinue | 
    Select-Object Id, ProcessName, StartTime, 
    @{N='Memory(MB)';E={[math]::Round($_.WorkingSet/1MB,2)}} | 
    Format-Table -AutoSize
```

**检查结果处理：**
- ✅ 进程存在 → 继续步骤 2
- ❌ 进程不存在 → 启动进程 → 验证启动成功

#### 步骤 2：检查端口状态
```powershell
# 检查端口监听
Get-NetTCPConnection -LocalPort <端口号> -ErrorAction SilentlyContinue | 
    Select-Object LocalPort, State, OwningProcess | 
    Format-Table -AutoSize

# 或使用 Test-NetConnection
Test-NetConnection -ComputerName 127.0.0.1 -Port <端口号> -InformationLevel Quiet
```

**检查结果处理：**
- ✅ Listen 状态 → 端口正常 → 继续步骤 3
- ❌ 无监听 → 重启服务 → 验证端口

#### 步骤 3：测试 HTTP 访问
```powershell
# 测试 HTTP 响应
try {
    $response = Invoke-WebRequest -Uri "http://127.0.0.1:<端口号>" -TimeoutSec 10 -UseBasicParsing
    Write-Host "HTTP 状态码：$($response.StatusCode)" -ForegroundColor Green
    Write-Host "响应长度：$($response.Content.Length) 字节" -ForegroundColor Green
} catch {
    Write-Host "HTTP 请求失败：$_" -ForegroundColor Red
}
```

**检查结果处理：**
- ✅ 状态码 200 → 服务正常 → 继续步骤 4
- ❌ 请求失败 → 检查服务日志 → 修复

#### 步骤 4：检查服务日志
```powershell
# 查看最后 20 行日志
Get-Content "<日志文件路径>" -Tail 20 | 
    Select-String "ERROR|Exception|Failed" -Context 2
```

**检查结果处理：**
- ✅ 无 ERROR → 服务正常 → 继续步骤 5
- ❌ 有 ERROR → 分析错误 → 修复

#### 步骤 5：检查前端文件
```powershell
# 检查 HTML/JS/CSS 文件
Get-ChildItem "<前端目录>" -Filter "*.html" | Select-Object Name, Length
Get-ChildItem "<前端目录>" -Filter "*.js" | Select-Object Name, Length
Get-ChildItem "<前端目录>" -Filter "*.css" | Select-Object Name, Length
```

**检查结果处理：**
- ✅ 文件存在 → 继续步骤 6
- ❌ 文件缺失 → 检查构建/打包

#### 步骤 6：浏览器截图验证
```powershell
# 打开浏览器并截图
Start-Process "http://127.0.0.1:<端口号>"
Start-Sleep -Seconds 5
# 截图（见步骤 1 的截图代码）
```

**检查结果处理：**
- ✅ 界面正常 → 问题已解决
- ❌ 界面空白/错误 → 继续步骤 7

#### 步骤 7：检查浏览器控制台
```
1. 按 F12 打开开发者工具
2. 点击 Console 标签
3. 查看红色错误
4. 截图错误信息
```

---

### 阶段 3：调用 Agent 协作

**当遇到以下情况时，必须调用专业 Agent：**

| 问题类型 | 调用 Agent | 任务描述 |
|---------|-----------|---------|
| 代码错误 | kf | 修复代码、重新打包 |
| 前端问题 | kf | 检查 HTML/JS/CSS |
| 网络问题 | kf | 诊断网络配置 |
| 配置问题 | kf | 检查配置文件 |
| 打包问题 | kf | 重新打包 EXE |
| 截图验证 | 自己 | 使用 PowerShell 或 browser 工具 |

**调用方式：**
```python
sessions_spawn(
    agentId="kf",
    label="问题诊断",
    mode="run",
    runtime="subagent",
    task="""【问题诊断】

问题描述：[详细描述]
已执行步骤：[列出已执行的诊断步骤]
发现的问题：[截图 + 错误信息]

请帮助：
1. 分析问题原因
2. 提供修复方案
3. 执行修复
4. 验证修复结果（截图）
"""
)
```

---

### 阶段 4：修复并验证

**修复后必须：**

1. ✅ **重启相关服务**
   ```powershell
   # 停止服务
   Get-Process -Name "node" | Stop-Process -Force
   Start-Sleep -Seconds 3
   
   # 启动服务
   Start-Process -FilePath "node" -ArgumentList "server.js"
   Start-Sleep -Seconds 5
   ```

2. ✅ **检查端口**
   ```powershell
   Test-NetConnection -ComputerName 127.0.0.1 -Port <端口号> -InformationLevel Quiet
   ```

3. ✅ **截图验证**
   ```powershell
   Start-Process "http://127.0.0.1:<端口号>"
   Start-Sleep -Seconds 5
   # 截图验证界面正常
   ```

4. ✅ **告知用户**
   ```
   ✅ 问题已解决！
   
   问题原因：[简述]
   修复方案：[简述]
   验证结果：[截图]
   ```

---

## ⚠️ 禁止行为（违反必罚）

### 绝对禁止

1. ❌ **不截图就诊断**
   - 错误：只看日志就下结论
   - 正确：先截图，再分析

2. ❌ **跳跃诊断步骤**
   - 错误：直接跳到复杂诊断
   - 正确：按顺序逐步检查

3. ❌ **不验证修复结果**
   - 错误：修复后不验证
   - 正确：修复后必须截图确认

4. ❌ **不调用专业 Agent**
   - 错误：自己处理所有问题
   - 正确：代码问题调用 kf

5. ❌ **凭经验猜测**
   - 错误："应该是 XXX 问题"
   - 正确：用数据说话（截图、日志、端口状态）

---

## 📊 今天的问题反思

### 问题 1：Modbus Master Pro 打包报错

**问题：** 用户报告"双击报错"

**错误处理：**
- ❌ 没有立即截图
- ❌ 凭经验判断是缺少 pyqtgraph
- ❌ 修复后没有截图验证

**正确处理：**
- ✅ 应该立即截图确认错误
- ✅ 截图显示"pyimod02_importers"错误
- ✅ 添加 hidden-import 参数
- ✅ 修复后截图验证

**教训：** 必须截图确认错误，不能凭经验猜测！

---

### 问题 2：飞书文档空白

**问题：** 用户报告"飞书看到的是空白"

**错误处理：**
- ❌ 使用 feishu_doc write 后没有验证
- ❌ 没有打开链接确认内容

**正确处理：**
- ✅ 应该用 feishu_doc read 验证内容
- ✅ 打开链接确认显示正常
- ✅ 截图给用户确认

**教训：** 写入后必须读取验证！

---

### 问题 3：飞书消息发送失败

**问题：** 第一次发送失败

**错误处理：**
- ❌ 缺少 target 参数
- ❌ 没有检查飞书 API 要求

**正确处理：**
- ✅ 应该先检查 message 工具参数要求
- ✅ 必须提供 target（接收者 ID）
- ✅ 发送后验证是否收到

**教训：** 调用工具前检查必需参数！

---

### 问题 4：龙虾管家/StarOffice 打不开

**问题：** 用户报告"打不开"、"还是不行"

**错误处理：**
- ❌ 没有先截图确认现象
- ❌ 清理缓存后没有验证
- ❌ 没有逐步检查进程、端口、HTTP
- ❌ 没有调用 kf agent 协助诊断

**正确处理：**
- ✅ 应该立即截图确认错误
- ✅ 按流程检查：进程→端口→HTTP→日志→前端
- ✅ 调用 kf agent 协助诊断
- ✅ 修复后截图验证

**教训：** 必须按标准流程逐步诊断！

---

## 🎯 标准诊断检查清单

### 每次问题诊断必查

**收到问题后：**
- [ ] 1. 截图确认问题现象
- [ ] 2. 告知用户"正在诊断"

**诊断过程：**
- [ ] 3. 检查进程状态
- [ ] 4. 检查端口状态
- [ ] 5. 测试 HTTP 访问
- [ ] 6. 检查服务日志
- [ ] 7. 检查前端文件
- [ ] 8. 浏览器截图验证
- [ ] 9. 检查浏览器控制台（如有错误）

**修复后：**
- [ ] 10. 重启相关服务
- [ ] 11. 检查端口正常
- [ ] 12. 截图验证界面正常
- [ ] 13. 告知用户问题已解决

---

## 📝 Agent 协作流程

### 何时调用 Agent

| 情况 | 调用 Agent | 说明 |
|------|-----------|------|
| 代码错误/打包问题 | kf | 修复代码、重新打包 |
| 前端显示问题 | kf | 检查 HTML/JS/CSS |
| 网络/端口问题 | kf | 诊断网络配置 |
| 配置文件问题 | kf | 检查配置 |
| 需要截图验证 | 自己 | 使用 PowerShell/browser |

### 调用 Agent 时必须提供

1. ✅ 问题截图
2. ✅ 已执行的诊断步骤
3. ✅ 发现的错误信息
4. ✅ 日志片段（如有）

---

## ✅ 承诺

**我承诺以后遇到问题：**

1. ✅ **首先截图** - 不截图不诊断
2. ✅ **按流程逐步检查** - 不跳跃步骤
3. ✅ **调用专业 Agent** - 代码问题找 kf
4. ✅ **修复后验证** - 截图确认正常
5. ✅ **完整反馈** - 告知用户问题原因 + 解决方案 + 验证结果

---

**本技能文件为强制执行流程，每次问题诊断必须严格遵守！** ✅
