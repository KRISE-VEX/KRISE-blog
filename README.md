# 🌟 我的技术博客网站

一个现代化、响应式的个人技术博客网站，展示编程经验、项目作品和技术分享。

## ✨ 功能特性

### 🎨 设计特色
- **现代化UI设计** - 简洁美观的界面设计
- **响应式布局** - 完美适配桌面端和移动端
- **流畅动画效果** - 丰富的交互动画和过渡效果
- **深色/浅色主题** - 支持主题切换（可扩展）

### 📱 响应式设计
- 完美适配各种屏幕尺寸
- 移动端友好的导航菜单
- 触摸友好的交互设计

### 🚀 核心功能
- **文章展示** - 优雅的博客文章卡片布局
- **项目作品集** - 展示个人项目和作品
- **联系表单** - 带验证的联系表单
- **平滑滚动** - 流畅的页面导航体验
- **搜索功能** - 文章搜索和筛选（可扩展）

## 🛠️ 技术栈

- **HTML5** - 语义化标签和现代HTML特性
- **CSS3** - Flexbox、Grid布局、CSS变量、动画
- **JavaScript (ES6+)** - 现代JavaScript特性和API
- **Font Awesome** - 图标库
- **Unsplash** - 高质量图片资源

## 📁 文件结构

```
blog-website/
├── index.html          # 主页面文件
├── styles.css          # 样式文件
├── script.js           # JavaScript功能文件
├── README.md           # 项目说明文档
└── assets/             # 资源文件夹（可选）
    ├── images/         # 图片资源
    ├── fonts/          # 字体文件
    └── icons/          # 图标文件
```

## 🚀 快速开始

### 1. 下载文件
将所有文件下载到同一个文件夹中。

### 2. 打开网站
直接双击 `index.html` 文件在浏览器中打开，或使用本地服务器：

```bash
# 使用Python启动本地服务器
python -m http.server 8000

# 使用Node.js的http-server
npx http-server

# 使用Live Server (VS Code插件)
# 右键点击index.html选择"Open with Live Server"
```

### 3. 访问网站
打开浏览器访问 `http://localhost:8000`

## 🎯 自定义配置

### 修改个人信息
编辑 `index.html` 文件中的以下内容：

```html
<!-- 修改网站标题 -->
<title>您的博客标题</title>

<!-- 修改导航栏标题 -->
<h2><i class="fas fa-code"></i> 您的博客名称</h2>

<!-- 修改个人简介 -->
<p>您的个人简介内容...</p>

<!-- 修改联系方式 -->
<span>your.email@example.com</span>
```

### 添加博客文章
在 `index.html` 的博客区块中添加新的文章卡片：

```html
<article class="blog-card">
    <div class="blog-image">
        <img src="文章封面图片URL" alt="文章标题">
        <div class="blog-category">文章分类</div>
    </div>
    <div class="blog-content">
        <div class="blog-meta">
            <span><i class="fas fa-calendar"></i> 发布日期</span>
            <span><i class="fas fa-user"></i> 作者</span>
        </div>
        <h3 class="blog-title">文章标题</h3>
        <p class="blog-excerpt">文章摘要内容...</p>
        <a href="文章链接" class="read-more">阅读更多 <i class="fas fa-arrow-right"></i></a>
    </div>
</article>
```

### 添加项目作品
在项目区块中添加新的项目卡片：

```html
<div class="project-card">
    <div class="project-image">
        <img src="项目截图URL" alt="项目名称">
        <div class="project-overlay">
            <a href="项目链接" class="project-link"><i class="fas fa-external-link-alt"></i></a>
        </div>
    </div>
    <div class="project-content">
        <h3>项目名称</h3>
        <p>项目描述...</p>
        <div class="project-tech">
            <span>技术栈1</span>
            <span>技术栈2</span>
        </div>
    </div>
</div>
```

### 修改主题色彩
在 `styles.css` 文件顶部修改CSS变量：

```css
:root {
    --primary-color: #2563eb;    /* 主色调 */
    --secondary-color: #1e40af;  /* 辅助色 */
    --accent-color: #f59e0b;     /* 强调色 */
    --text-color: #1f2937;       /* 文字颜色 */
    /* ... 其他颜色变量 */
}
```

## 🎨 样式定制

### 字体修改
```css
body {
    font-family: '您的字体', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
```

### 布局调整
```css
/* 修改容器最大宽度 */
.container {
    max-width: 1400px; /* 默认1200px */
}

/* 修改区块间距 */
.blog-section {
    padding: 120px 0; /* 默认100px 0 */
}
```

## 🔧 高级功能

### 添加搜索功能
可以在博客区块添加搜索框：

```html
<div class="search-container">
    <input type="text" id="searchInput" placeholder="搜索文章...">
    <button id="searchBtn"><i class="fas fa-search"></i></button>
</div>
```

### 添加文章分类筛选
```html
<div class="filter-container">
    <button class="filter-btn active" data-category="all">全部</button>
    <button class="filter-btn" data-category="编程">编程</button>
    <button class="filter-btn" data-category="游戏开发">游戏开发</button>
</div>
```

### 添加暗色主题
```css
[data-theme="dark"] {
    --bg-color: #1a1a1a;
    --text-color: #ffffff;
    /* 其他暗色主题变量 */
}
```

## 📱 移动端优化

网站已经内置了完整的响应式设计，包括：

- 移动端导航菜单
- 触摸友好的按钮大小
- 优化的字体大小和间距
- 移动端专用的布局调整

## 🚀 部署上线

### GitHub Pages
1. 将代码推送到GitHub仓库
2. 在仓库设置中启用GitHub Pages
3. 选择主分支作为源
4. 访问 `https://yourusername.github.io/repository-name`

### Netlify
1. 将代码推送到Git仓库
2. 连接Netlify到您的仓库
3. 自动部署完成

### Vercel
1. 导入Git仓库到Vercel
2. 自动检测并部署
3. 获得自定义域名

## 🤝 贡献指南

欢迎提交Issues和Pull Requests来改进这个项目！

### 开发环境设置
1. Fork项目仓库
2. 克隆到本地
3. 创建功能分支
4. 提交更改
5. 推送到分支
6. 创建Pull Request

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- [Font Awesome](https://fontawesome.com/) - 图标库
- [Unsplash](https://unsplash.com/) - 高质量图片
- 所有开源贡献者

## 📞 联系方式

- 邮箱: your.email@example.com
- GitHub: [yourusername](https://github.com/yourusername)
- 网站: [yourwebsite.com](https://yourwebsite.com)

---

⭐ 如果这个项目对您有帮助，请给它一个星标！
