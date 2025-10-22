# 表单提交替代方案

## 1. **Formspree** (推荐 - 最简单)

### 优点：
- 无需后端代码
- 自动发送邮件到您的邮箱
- 免费版本支持50个提交/月
- 内置垃圾邮件过滤
- 支持文件上传

### 设置步骤：
1. 访问 [formspree.io](https://formspree.io)
2. 注册账户
3. 创建新表单
4. 获取表单ID（类似：`xrgkqyvw`）
5. 将 `contact.html` 中的 `YOUR_FORM_ID` 替换为真实ID

### 费用：
- 免费：50提交/月
- 付费：$10/月起，无限制提交

---

## 2. **Netlify Forms** (推荐 - 如果使用Netlify托管)

### 优点：
- 与Netlify托管完美集成
- 免费版本支持100个提交/月
- 自动垃圾邮件过滤
- 无需额外配置

### 设置步骤：
1. 将网站部署到Netlify
2. 在表单标签中添加 `netlify` 属性
3. 自动开始接收提交

### 费用：
- 免费：100提交/月
- 付费：$19/月起

---

## 3. **EmailJS** (推荐 - 纯前端邮件发送)

### 优点：
- 纯前端解决方案
- 支持多种邮件服务
- 免费版本支持200个邮件/月
- 无需后端

### 设置步骤：
1. 注册 [EmailJS](https://www.emailjs.com)
2. 连接邮件服务（Gmail、Outlook等）
3. 创建邮件模板
4. 集成JavaScript SDK

### 费用：
- 免费：200邮件/月
- 付费：$15/月起

---

## 4. **Google Forms** (最简单但功能有限)

### 优点：
- 完全免费
- 无需任何代码
- 自动收集到Google Sheets

### 缺点：
- 样式定制有限
- 用户体验不如自定义表单

### 设置步骤：
1. 创建Google Form
2. 嵌入到网站中
3. 或重定向到Google Form

---

## 5. **自定义后端API** (最灵活)

### 技术选择：
- **Node.js + Express**
- **Python + Flask/Django**
- **PHP**
- **Vercel Functions**
- **Netlify Functions**

### 优点：
- 完全控制
- 可以集成任何数据库
- 自定义业务逻辑

### 缺点：
- 需要开发时间
- 需要维护服务器

---

## 推荐方案对比

| 方案 | 设置难度 | 费用 | 功能 | 推荐度 |
|------|----------|------|------|--------|
| Formspree | ⭐ | 免费/付费 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Netlify Forms | ⭐ | 免费/付费 | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| EmailJS | ⭐⭐ | 免费/付费 | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Google Forms | ⭐ | 免费 | ⭐⭐ | ⭐⭐⭐ |
| 自定义API | ⭐⭐⭐⭐⭐ | 服务器费用 | ⭐⭐⭐⭐⭐ | ⭐⭐ |

## 当前实现状态

我已经将代码修改为使用 **Formspree**，这是最简单且可靠的方案。

### 下一步操作：
1. 访问 [formspree.io](https://formspree.io) 注册账户
2. 创建新表单
3. 获取表单ID
4. 将 `contact.html` 中的 `YOUR_FORM_ID` 替换为真实ID
5. 测试表单提交

### 表单字段映射：
- `service` → 服务类型
- `organization-type` → 机构类型  
- `name` → 姓名
- `email` → 邮箱
- `phone` → 电话
- `contact-method` → 联系方式
- `timeline` → 时间安排
- `message` → 消息内容

提交后，您将收到包含所有表单数据的邮件。
