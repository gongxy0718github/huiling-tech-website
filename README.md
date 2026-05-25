# 公司网站快速部署指南

## 📁 当前项目结构

```
company-website/
├── index.html          # 网站主页（已创建）
├── images/            # 图片文件夹（放置您的logo和产品图）
├── assets/            # 其他资源文件夹
└── README.md          # 本说明文档
```

## 🎯 下一步操作（按顺序执行）

### 1️⃣ 自定义网站内容（30分钟）

打开 `index.html` 文件，替换以下内容：

**公司信息：**
- 将 "您的公司名称" 替换为您的实际公司名称
- 将 "专业的XXX服务提供商" 替换为您的slogan
- 替换邮箱、电话、地址等联系信息

**服务内容：**
在 `<div class="services-grid">` 部分，修改三个服务卡片的内容：
```html
<div class="service-card">
    <h3>您的服务名称</h3>
    <p>服务的详细描述...</p>
</div>
```

**公司简介：**
在 `<section class="about">` 部分，写入100-300字的公司介绍

### 2️⃣ 添加公司logo和图片（10分钟）

1. 将您的logo文件（PNG格式最佳）重命名为 `logo.png`
2. 放入 `images/` 文件夹
3. 将产品/服务图片也放入 `images/` 文件夹
4. 在 `index.html` 中使用：
   ```html
   <img src="images/logo.png" alt="公司logo" style="max-width: 200px;">
   ```

### 3️⃣ 本地测试（5分钟）

**方法一：直接用浏览器打开**
1. 双击 `index.html` 文件
2. 网站会在浏览器中打开
3. 检查所有内容是否正常显示
4. 在手机浏览器中打开测试（发送文件到手机或用手机浏览器访问）

**方法二：使用本地服务器（推荐）**
```bash
# 在命令行中进入项目目录
cd /Users/gongxiaoyu/gxy-cc/company-website

# 启动本地服务器
python3 -m http.server 8000

# 然后在浏览器访问
# http://localhost:8000
```

### 4️⃣ 部署到Vercel（10分钟，免费）

**步骤：**

1. **注册GitHub账号**（如果没有）
   - 访问 [github.com](https://github.com)
   - 注册免费账号

2. **安装Git**（如果没有）
   ```bash
   # 检查是否已安装
   git --version
   ```

3. **创建Git仓库**
   ```bash
   cd /Users/gongxiaoyu/gxy-cc/company-website
   git init
   git add .
   git commit -m "Initial commit"
   ```

4. **推送到GitHub**
   - 在GitHub创建新仓库（命名为 `company-website`）
   - 执行：
     ```bash
     git remote add origin https://github.com/你的用户名/company-website.git
     git branch -M main
     git push -u origin main
     ```

5. **部署到Vercel**
   - 访问 [vercel.com](https://vercel.com)
   - 使用GitHub账号登录
   - 点击 "Add New Project"
   - 选择 `company-website` 仓库
   - 点击 "Deploy"

   **几分钟后，您的网站就会上线！** 🎉

6. **获取免费域名**
   - Vercel会分配一个免费域名：`your-project.vercel.app`
   - 记下这个域名，后面会用到

### 5️⃣ 绑定自己的域名（可选，15分钟）

如果您已经购买了自己的域名（如 `yourcompany.com`）：

1. **在Vercel中添加域名**
   - 进入项目设置 → Domains
   - 添加您的域名

2. **配置DNS**
   - Vercel会提供DNS记录
   - 去您的域名注册商（阿里云/腾讯云等）添加这些DNS记录
   - 等待10-30分钟生效

3. **完成！**
   - 访问您的域名，网站应该正常显示

## 🎨 自定义样式（可选）

如果您想修改颜色和样式，在 `index.html` 的 `<style>` 标签中修改：

```css
:root {
    --primary-color: #2563eb;      /* 主色调 */
    --secondary-color: #1e40af;    /* 次要色调 */
    --text-dark: #1f2937;          /* 深色文字 */
    --text-light: #6b7280;         /* 浅色文字 */
}
```

## 📱 移动端适配

网站已经内置响应式设计，会自动适配：
- 桌面电脑（宽度 > 768px）
- 平板电脑（宽度 768px - 1024px）
- 手机（宽度 < 768px）

## 🔧 常见问题

**Q: 如何修改网站标题？**
A: 修改 `<title>` 标签中的内容

**Q: 如何添加更多服务项目？**
A: 复制 `<div class="service-card">` 块，粘贴到合适位置

**Q: 如何添加联系方式表单？**
A: 可以使用免费表单服务（如 Formspree）或联系功能

**Q: Vercel免费额度够用吗？**
A: 够用！Vercel免费版包括：
- 无限带宽
- 100GB存储
- 每月100次构建
- 完全满足个人和小企业需求

## 💡 进阶功能（需要时再添加）

- 在线咨询/预约功能
- 产品图片轮播
- 客户案例展示
- 新闻/博客功能
- 多语言支持

## 📞 需要帮助？

如果在部署过程中遇到问题，可以：
1. 检查Vercel的部署日志
2. 确保所有文件都在仓库中
3. 重新部署（在Vercel控制台点击Redeploy）

---

**恭喜！您的网站很快就会上线了！** 🚀
