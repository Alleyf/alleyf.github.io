# alleyf's Blog

[![Hexo Version](https://img.shields.io/badge/Hexo-7.0.0-orange?style=flat)](https://hexo.io/)
[![Theme](https://img.shields.io/badge/Theme-Fluid-blue?style=flat)](https://github.com/fluid-dev/hexo-theme-fluid)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)

> **一个有趣的业余blogger，分享有用的技术文章和学习心得**

## 📖 项目简介

这是 alleyf 的个人技术博客，基于 Hexo 静态博客框架和 Fluid 主题构建。博客涵盖了计算机科学、人工智能、后端开发、运维技术、科研学习等多个领域的技术文章和学习笔记。

### 主要特色

- 🎨 **Material Design 风格**：使用 Fluid 主题，界面简洁美观
- 📱 **响应式设计**：支持多端访问，移动端友好
- 🌙 **暗色模式**：支持明暗主题切换
- 🔍 **本地搜索**：内置文章搜索功能
- 📊 **访问统计**：集成网页访问统计
- 💬 **评论系统**：支持多种评论插件
- 🎵 **多媒体支持**：集成音频、视频播放器

## 🚀 技术栈

### 核心框架
- **Hexo 7.0.0** - 静态博客生成器
- **Node.js** - 运行环境

### 主题与样式
- **hexo-theme-fluid 1.9.4** - Material Design 风格主题
- **hexo-theme-landscape 1.0.0** - 备用主题
- **Stylus** - CSS 预处理器

### 功能插件
- **hexo-deployer-git 4.0.0** - Git 部署
- **hexo-generator-feed 3.0.0** - RSS 订阅
- **hexo-renderer-marked 6.1.1** - Markdown 渲染
- **hexo-renderer-ejs 2.0.0** - EJS 模板引擎
- **hexo-tag-mmedia 1.2.1** - 多媒体标签支持

### 开发工具
- **Husky 8.0.3** - Git hooks 管理
- **Live2D** - 看板娘插件

## 📁 项目结构

```
alleyf.github.io/
├── source/                    # 源文件目录
│   ├── _posts/               # 博客文章
│   │   ├── 后端开发/         # 后端技术文章
│   │   ├── 前端开发/         # 前端技术文章
│   │   ├── 运维开发/         # 运维相关文章
│   │   ├── 科研学习/         # 科研学习笔记
│   │   ├── 课程学习/         # 课程学习资料
│   │   ├── 算法学习/         # 算法学习笔记
│   │   ├── 艺术生活/         # 生活艺术类文章
│   │   ├── 中间件和工具/     # 工具使用教程
│   │   └── 竞赛挑战/         # 竞赛相关内容
│   ├── about/                # 关于页面
│   ├── categories/           # 分类页面
│   ├── tags/                 # 标签页面
│   └── gallery/              # 图库页面
├── themes/                   # 主题目录
│   ├── fluid/               # Fluid 主题
│   └── landscape/           # Landscape 主题
├── _config.yml              # Hexo 配置文件
├── package.json             # 项目依赖
└── db.json                  # 数据库文件
```

## 🛠️ 安装与使用

### 环境要求

- Node.js >= 10.13.0
- Git

### 快速开始

1. **克隆仓库**
   ```bash
   git clone https://github.com/Alleyf/alleyf.github.io.git
   cd alleyf.github.io
   ```

2. **安装依赖**
   ```bash
   npm install
   ```

3. **本地运行**
   ```bash
   npm run server
   # 或
   hexo server
   ```

4. **生成静态文件**
   ```bash
   npm run build
   # 或
   hexo generate
   ```

5. **部署到 GitHub Pages**
   ```bash
   npm run deploy
   # 或
   hexo deploy
   ```

### 可用脚本

- `npm run server` - 启动本地开发服务器
- `npm run build` - 生成静态文件到 `public` 目录
- `npm run clean` - 清除缓存和生成的文件
- `npm run deploy` - 部署到配置的 Git 仓库

## 📝 内容分类

### 技术文章
- **后端开发**：Spring Boot、Spring Cloud、微服务架构等
- **前端开发**：Vue.js、HTML5/CSS3/JavaScript、uni-app 等
- **运维开发**：Docker、Kubernetes、GPU 部署、性能测试等
- **中间件和工具**：Redis、Git、正则表达式等

### 科研学习
- **机器学习**：深度学习、计算机视觉、PyTorch 等
- **论文总结**：LLM、时序知识图谱、可解释性等前沿研究
- **学习方法**：论文阅读、科研思路、LaTeX 等

### 课程学习
- **编程基础**：Java、算法、数据结构等
- **专业课程**：操作系统、嵌入式系统、信号处理等

### 生活艺术
- **摄影技巧**：人像摄影、调色基础、摄影审美等

## 🌐 在线访问

- **博客主页**：[https://Alleyf.github.io](https://Alleyf.github.io)
- **GitHub 仓库**：[https://github.com/Alleyf/alleyf.github.io](https://github.com/Alleyf/alleyf.github.io)

## 📊 统计信息

- **文章总数**：100+ 篇技术文章
- **分类数量**：10+ 个主要分类
- **标签数量**：50+ 个技术标签
- **建站时间**：2022 年

## 🤝 贡献指南

欢迎对本项目提出建议和贡献！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

- [Hexo](https://hexo.io/) - 强大的静态博客框架
- [Fluid](https://github.com/fluid-dev/hexo-theme-fluid) - 优雅的主题设计
- [GitHub Pages](https://pages.github.com/) - 免费的静态网站托管服务

## 📮 联系方式

- **邮箱**：[请查看关于页面](https://Alleyf.github.io/about/)
- **微信公众号**：[请查看关于页面](https://Alleyf.github.io/about/)
- **个人主页**：[https://Alleyf.github.io](https://Alleyf.github.io)

---

<div align="center">

**如果觉得这个项目对您有帮助，请给个 ⭐ Star 支持一下！**

</div>