# 🍪 爱回收Cookie同步工具

Chrome浏览器扩展，用于快速复制session cookies，支持多域名配置管理。

## ✨ 主要功能

### 1. **Cookie复制**
- 从源地址复制所有cookies到目标地址
- 保留HttpOnly、Secure等属性
- 支持http/https协议自动适配

### 2. **多配置管理** 🆕
- 保存多组源地址和目标地址配置
- 快速切换常用配置
- 配置持久化存储

### 3. **登录状态检测**
- 自动检测源地址是否登录
- 未登录时提示并提供快速跳转按钮

### 4. **Cookie详情查看**
- 查看所有复制的cookie详细信息
- 包含名称、值、域名、路径、过期时间等

### 5. **自动保存**
- 输入框内容自动保存
- 下次打开自动恢复上次状态

## 🚀 快速开始

### 安装扩展

1. 打开Chrome浏览器
2. 访问 `chrome://extensions/`
3. 开启"开发者模式"
4. 点击"加载已解压的扩展程序"
5. 选择项目文件夹

### 基本使用

#### 方式1：直接复制（临时使用）

1. 点击扩展图标打开弹窗
2. 输入源地址（如：`http://dev.aihuishou.com:9910/ai-task`）
3. 输入目标地址（如：`http://local.aihuishou.com:8000/ai-task`）
4. 点击"🔄 复制 Cookies"

#### 方式2：保存配置（推荐，常用配置）

1. 输入配置名称（如："开发环境"、"测试环境"）
2. 输入源地址和目标地址
3. 点击"💾 保存当前配置"
4. 配置保存后会显示在"已保存的配置"列表中

#### 使用已保存的配置

1. 在"已保存的配置"列表中找到需要的配置
2. 点击"使用"按钮
3. 配置自动填充到输入框
4. 点击"🔄 复制 Cookies"

#### 删除配置

- 点击配置项右侧的"删除"按钮
- 确认后删除

## 📖 使用场景

### 场景1：开发环境同步session

**问题**：本地开发时需要登录态，但不想每次都输入账号密码

**解决**：
1. 保存配置："开发环境"
   - 源：`http://dev.aihuishou.com:9910/ai-task`
   - 目标：`http://local.aihuishou.com:8000/ai-task`
2. 在开发环境登录一次
3. 使用扩展复制cookie到本地
4. 本地环境即可保持登录态

### 场景2：多环境管理

**问题**：需要在多个环境间切换（开发、测试、预发布）

**解决**：
1. 保存多个配置：
   - "开发环境"：dev → local
   - "测试环境"：test → local
   - "预发布"：staging → local
2. 需要哪个环境，点击"使用"即可快速切换

### 场景3：登录失效自动提醒

**问题**：源地址session过期，复制失败

**解决**：
- 扩展自动检测登录状态
- 失效时显示"🔑 打开源地址去登录"按钮
- 点击按钮快速跳转登录

## 🔧 项目结构

```
aihuishouDevCookie/
├── manifest.json       # 扩展配置文件
├── popup.html          # 弹窗界面
├── popup.js            # 弹窗逻辑（配置管理、UI交互）
├── background.js       # 后台服务（cookie操作）
├── icons/              # 图标文件夹
│   └── favicon.ico
└── README.md           # 使用说明
```

## 🎯 核心功能说明

### Cookie属性保留

扩展会保留以下cookie属性：
- ✅ `name` - cookie名称
- ✅ `value` - cookie值
- ✅ `domain` - 域名
- ✅ `path` - 路径
- ✅ `httpOnly` - HttpOnly标记
- ✅ `secure` - Secure标记（根据目标协议自动调整）
- ✅ `sameSite` - SameSite策略
- ✅ `expirationDate` - 过期时间

### 智能协议处理

- 目标是http时，自动设置`secure: false`
- 目标是https时，保留原始`secure`值

### 配置存储

所有配置保存在Chrome的`chrome.storage.local`中，包括：
- 已保存的配置列表
- 当前输入的地址
- 上次操作状态

## 💡 常见问题

### Q: 为什么cookie没有复制成功？

A: 可能的原因：
1. 源地址未登录（检查是否显示登录提示）
2. 目标地址不正确
3. 浏览器权限不足（重新加载扩展）

### Q: HttpOnly的cookie能复制吗？

A: 可以！扩展使用`chrome.cookies` API，拥有特殊权限，可以读写HttpOnly的cookie。

### Q: 配置保存在哪里？

A: 保存在Chrome的本地存储中，卸载扩展后会清除。

### Q: 支持跨域复制吗？

A: 支持！可以从任何http/https域名复制到任何其他域名。

## 🔒 权限说明

扩展需要以下权限：

- `cookies` - 读取和设置cookie
- `storage` - 保存配置和状态
- `tabs` - 打开新标签页（登录跳转）
- `host_permissions` - 访问所有http/https网站

## 📝 更新日志

### v1.1 (2025-10-24)
- 🎉 新增多配置管理功能
- ✨ 支持保存和切换多组URL配置
- 🔄 优化界面布局
- 📦 配置持久化存储

### v1.0 (初始版本)
- ✅ 基础cookie复制功能
- ✅ 登录状态检测
- ✅ Cookie详情查看
- ✅ 状态自动保存

## 🤝 贡献

欢迎提交Issue和Pull Request！

## 📄 许可证

MIT License
