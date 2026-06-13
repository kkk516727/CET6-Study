# CET-6 六级刷题系统

2024-2025年CET-6真题交互式练习应用，基于Electron开发的桌面应用。

## 功能特点

- 12套完整真题（2024年6月 - 2025年12月）
- 听力、阅读、写作、翻译全题型覆盖
- 答题卡概览，快速跳转
- 实时计时和分数预估
- 交卷后显示错题解析

## 安装使用

### 方法一：下载安装包

从 [Releases](../../releases) 页面下载最新版本安装包，双击运行即可。

### 方法二：从源码构建

```bash
# 克隆仓库
git clone https://github.com/kkk516727/CET6-Study.git
cd CET6-Study

# 安装依赖
npm install

# 开发模式运行
npm start

# 打包为Windows应用
npm run build
```

## 技术栈

- Electron 33
- 纯HTML/CSS/JavaScript
- 无需后端服务器

## 项目结构

```
├── main.js          # Electron主进程
├── app.html         # 应用主页面（包含所有题目数据）
├── icon.ico         # 应用图标
└── package.json     # 项目配置
```

## 许可证

MIT License
