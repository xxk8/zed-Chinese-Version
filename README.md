# Zed 编辑器中文版 - 增强版

<div align="center">
  <img src="./image/Zed.png" alt="Zed中文版" width="600"/>
  <br/>
  <img src="./image/image.png" alt="Zed界面展示" width="600"/>
  <br/><br/>
  
  ### 📥 快速下载
  
  [![下载 Zed 中文版](https://img.shields.io/badge/下载-Zed%20中文版-blue?style=for-the-badge&logo=download)](https://github.com/xxk8/zed-cn/releases/latest)
  
  <a href="https://github.com/xxk8/zed-cn/releases/tag/v0.1.0">
    <img src="https://img.shields.io/badge/下载源码-ZIP-green?style=for-the-badge&logo=github" alt="下载源码"/>
  </a>
  
</div>

---

🚀 **基于 [Nriver/zed-translation](https://github.com/Nriver/zed-translation) 的二次开发和增强版本**

> 💡 本项目在原有翻译功能的基础上，增加了图形化管理界面、一键安装、.app 包集成等现代化功能，让 Zed 中文版的安装和使用更加便捷。

[![Stars](https://img.shields.io/github/stars/xxk8/zed-cn)](https://github.com/xxk8/zed-cn)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Based on](https://img.shields.io/badge/based%20on-Nriver%2Fzed--translation-green.svg)](https://github.com/Nriver/zed-translation)

## 🌟 增强功能

相比原项目，本版本新增：

- 🖥️ **Electron 图形管理器** - 现代化的 GUI 界面，支持一键安装、更新、卸载
- 🍎 **macOS .app 包** - 原生 macOS 应用体验，双击即可启动
- ⚡ **快速安装模式** - 基于官方 Zed + 中文环境变量，30秒内完成安装
- 🐍 **Python GUI 安装器** - 轻量级图形界面备选方案
- 🔧 **智能启动器** - 自动检测系统环境，提供最佳安装方案
- 📱 **多平台支持** - Windows、macOS、Linux 全平台兼容

## 🚀 快速开始

### 推荐方式：智能启动器

```bash
# 克隆项目
git clone https://github.com/xxk8/zed-cn.git
cd zed-cn

# 运行智能启动器
./quick_start.sh
```

### 图形界面安装（推荐）

```bash
# Electron 图形管理器
cd zed-chinese-manager && npm install && npm start

# 或使用 Python GUI
python3 zed_chinese_installer.py
```

### 手动安装（macOS）

```bash
# 确保已安装官方 Zed
brew install --cask zed

# 创建中文版 .app 包
./create_zed_chinese_app.sh

# 启动
open "~/Applications/Zed中文版.app"
```

## 📍 安装位置

```
~/Applications/Zed中文版.app  (macOS)
~/Applications/zed-chinese    (Linux)
```

## 🎯 主要特性

### ✨ 用户体验优化

- **一键安装** - 无需手动编译，30秒完成安装
- **图形化界面** - 直观的安装和管理界面
- **原生集成** - macOS .app 包，完美系统集成
- **智能检测** - 自动检测系统环境和依赖

### 🔧 技术改进

- **轻量化设计** - 基于官方 Zed，避免重复编译
- **模块化架构** - 多种安装方式，灵活选择
- **错误处理** - 完善的错误提示和恢复机制
- **版本管理** - 智能版本检查和更新提醒

### 🌐 多语言支持

- **完整中文化** - 菜单、对话框、设置页面全中文
- **可扩展性** - 支持添加其他语言翻译
- **字体优化** - 针对中文字体显示优化

## 📖 使用文档

查看 [ZED_CHINESE_FINAL_GUIDE.md](ZED_CHINESE_FINAL_GUIDE.md) 获取完整的安装和使用指南。

## 🛠️ 开发和贡献

### 项目结构

```
zed-cn/
├── 📱 图形界面
│   ├── zed-chinese-manager/     # Electron 管理器
│   └── zed_chinese_installer.py # Python GUI 安装器
├── 🔧 核心脚本
│   ├── create_zed_chinese_app.sh # .app 包创建
│   ├── launch_zed_chinese.sh     # 启动脚本
│   └── quick_start.sh            # 智能启动器
├── 🌐 翻译文件
│   ├── translations_cn.py       # 中文翻译词典
│   ├── 2.trans.py               # 翻译应用脚本
│   └── fix_menu_flicker.py      # 菜单修复
└── 📚 文档
    ├── README.md                # 项目说明
    └── ZED_CHINESE_FINAL_GUIDE.md # 完整指南
```

### 参与贡献

1. Fork 本项目
2. 创建功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

## 🙏 致谢

### 原项目贡献

本项目基于 [Nriver/zed-translation](https://github.com/Nriver/zed-translation) 进行二次开发，特别感谢：

- **Nriver** - 原始中文翻译项目的创建者
- **Zed 开发团队** - 创造了优秀的编辑器
- **开源社区** - 为项目发展提供的支持和反馈

### 许可声明

- 原始翻译内容和核心逻辑基于 [Nriver/zed-translation](https://github.com/Nriver/zed-translation)
- 增强功能和改进在 AGPL-3.0 许可下开源
- 尊重原项目的 AGPL-3.0 许可协议

## 📞 支持和反馈

- **问题报告**: [GitHub Issues](https://github.com/xxk8/zed-cn/issues)
- **功能建议**: [GitHub Discussions](https://github.com/xxk8/zed-cn/discussions)
- **原项目**: [Nriver/zed-translation](https://github.com/Nriver/zed-translation)

## 📄 许可证

本项目在 [AGPL-3.0](LICENSE) 许可下发布，继承自原项目 [Nriver/zed-translation](https://github.com/Nriver/zed-translation)。

---

⭐ 如果这个项目对您有帮助，请给我们一个 Star！

💡 同时也请支持原项目 [Nriver/zed-translation](https://github.com/Nriver/zed-translation)！
