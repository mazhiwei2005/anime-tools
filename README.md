# 📺 动漫工具集合

> 动漫下载和查询工具集，支持稀饭动漫、通用动漫下载、标题查询、集数查询等功能

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey.svg)

## 📦 工具列表

| 工具 | 功能 | 路径 |
|------|------|------|
| **动漫下载器** | 从稀饭动漫下载视频 | `动漫下载器/` |
| **动漫下载工具** | 通用动漫下载工具 | `动漫下载工具/` |
| **稀饭动漫下载器** | 稀饭动漫专用下载器 | `稀饭动漫下载器/` |
| **动漫标题查询** | 查询动漫标题信息 | `动漫标题查询/` |
| **动漫集数查询器** | 查询动漫集数信息 | `动漫集数查询器/` |

## 🚀 快速开始

### 环境要求
- Python 3.10+
- FFmpeg
- 网络连接

### 安装步骤

1. **克隆仓库**
```bash
git clone https://github.com/mazhiwei2005/动漫工具.git
cd 动漫工具
```

2. **安装依赖**
```bash
pip install requests beautifulsoup4
```

3. **配置 FFmpeg**
```bash
# 下载 FFmpeg 并添加到 PATH
# 或者将 ffmpeg.exe 放在各工具目录下
```

## 🎯 使用指南

### 动漫下载器
```bash
cd 动漫下载器
python universal_downloader.py
```

**功能：**
- 从稀饭动漫下载视频
- 支持多线路下载
- 支持断点续传
- 支持批量下载

**使用：**
1. 输入动漫链接
2. 选择下载线路
3. 选择保存目录
4. 开始下载

### 动漫下载工具
```bash
cd 动漫下载工具
python anime_downloader.py
```

**功能：**
- 通用动漫下载工具
- 支持多个动漫网站
- 自动解析视频地址
- 批量下载支持

**使用：**
1. 输入动漫网址
2. 选择下载集数
3. 开始下载

### 稀饭动漫下载器
```bash
cd 稀饭动漫下载器
python fsdm_downloader.py
```

**功能：**
- 稀饭动漫专用下载器
- 支持批量下载
- 自动命名文件
- 断点续传

**使用：**
1. 输入稀饭动漫链接
2. 选择下载集数
3. 开始下载

### 动漫标题查询
```bash
cd 动漫标题查询
python title_query.py
```

**功能：**
- 查询动漫标题信息
- 支持中日文查询
- 显示动漫详情
- 获取评分信息

**使用：**
1. 输入动漫名称
2. 选择查询语言
3. 获取查询结果

### 动漫集数查询器
```bash
cd 动漫集数查询器
python episode_query.py
```

**功能：**
- 查询动漫集数信息
- 显示每集标题
- 获取更新时间
- 支持批量查询

**使用：**
1. 输入动漫名称
2. 选择查询动漫
3. 获取集数信息

## ⚙️ 配置说明

### 下载配置
```json
{
  "save_dir": "G:\\测试下载",
  "domain": "dm.xifanacg.com",
  "线路": 1,
  "并发数": 3,
  "重试次数": 3
}
```

### 查询配置
```json
{
  "query_source": "anilist",
  "language": "zh",
  "cache_enabled": true
}
```

## 📁 项目结构

```
动漫工具/
├── 动漫下载器/            # 通用动漫下载
│   ├── universal_downloader.py
│   ├── config.json
│   └── start.bat
├── 动漫下载工具/          # 稀饭动漫下载
│   ├── anime_downloader.py
│   └── start.bat
├── 稀饭动漫下载器/        # 稀饭专用下载
│   ├── fsdm_downloader.py
│   └── start.bat
├── 动漫标题查询/          # 标题查询工具
│   ├── title_query.py
│   └── start.bat
├── 动漫集数查询器/        # 集数查询工具
│   ├── episode_query.py
│   └── start.bat
└── README.md
```

## 🔧 高级功能

### 批量下载
- 批量下载多个动漫
- 批量下载多个集数
- 批量下载整个系列

### 自动命名
- 自动识别动漫名称
- 自动命名集数
- 自动创建文件夹

### 断点续传
- 支持暂停下载
- 支持继续下载
- 支持失败重试

## 📊 性能优化

### 下载优化
- 多线程下载
- 分块下载
- 自动重试

### 网络优化
- 请求间隔控制
- 代理支持
- 超时设置

## 🐛 常见问题

### Q: 下载速度慢？
A: 尝试切换下载线路，或检查网络连接。

### Q: 下载失败？
A: 检查链接是否有效，检查网络连接。

### Q: 查询结果不准确？
A: 尝试使用更精确的关键词。

### Q: 视频无法播放？
A: 检查视频格式，尝试使用其他播放器。

## 📝 更新日志

### v1.0 (2025-06-01)
- 初始版本发布
- 包含动漫下载器
- 包含动漫下载工具
- 包含稀饭动漫下载器
- 包含动漫标题查询
- 包含动漫集数查询器

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🙏 致谢

- [稀饭动漫](https://dm.xifanacg.com/) - 动漫资源
- [AniList](https://anilist.co/) - 动漫数据库
- [FFmpeg](https://ffmpeg.org/) - 视频处理框架

## 📞 联系方式

- GitHub: [@mazhiwei2005](https://github.com/mazhiwei2005)
- Email: 359923331@qq.com

---

⭐ 如果这个项目对你有帮助，请给个 Star 支持一下！
