# DailyLearn

A structured learning and knowledge management system for daily study and review.

## 🎯 核心理念
- **体系化学习**: 通过层级标签和主题分类，构建完整的知识体系
- **自动化管理**: 利用脚本自动创建笔记、统计数据、同步主题
- **链接思维**: 建立知识间的关联，形成网络化学习结构

## 📁 目录结构

```
DailyLearn/
├── 00-Meta/           # 元数据和配置文件（体系化+自动化核心）
├── 01-Daily/          # 每日学习笔记
├── 02-Topics/         # 主题式学习内容
├── 03-Code/           # 代码实践
├── 04-Resources/      # 学习资源
├── 05-Review/         # 复习材料
└── 99-Archive/        # 归档内容
```

## 📋 使用流程

### 1. 每日学习
- 使用 `python scripts/new.py` 创建今日笔记
- 参考 `template.md` 填写学习内容
- 使用层级标签分类知识

### 2. 定期维护
- 每周运行 `python scripts/stats.py --weekly` 查看统计
- 每月运行 `python scripts/sync-topics.py` 自动抽取主题
- 使用 `python scripts/scan-tags.py #tag` 搜索特定标签

### 3. 知识链接
- 参考 `crosslink-guide.md` 建立跨文件链接
- 使用 `python scripts/build-index.py` 生成全局索引

## 🏷️ 标签体系
- 使用层级标签：`#lang/python`、`#framework/react`
- 参考 `tag-cheatsheet.md` 了解完整标签体系
- 遵循 `category/subcategory` 格式

## 📄 重要文档
- `template.md` - 内容模板和格式指南
- `tag-cheatsheet.md` - 标签规范和层级体系
- `crosslink-guide.md` - 跨文件链接规范
- `config/settings.yaml` - 脚本配置文件

## 🚀 快速开始

1. **创建今日笔记**：
   ```bash
   python scripts/new.py
   ```

2. **搜索特定主题**：
   ```bash
   python scripts/scan-tags.py #lang/python
   ```

3. **同步主题**：
   ```bash
   python scripts/sync-topics.py --min-lines 4 --tag python
   ```

4. **生成统计**：
   ```bash
   python scripts/stats.py --weekly
   ```

## 📝 命名规范

### 文件命名
- Daily: `YYYY-MM-DD.md`
- Topics: `category/topic-name.md`
- Code: `language/concept.md`
- Review: `YYYY-WXX.md` (Weekly), `YYYY-MM.md` (Monthly)

### 标签规范
- 使用英文，小写，连字符分隔
- 层级不超过3级：`#level1/level2/level3`
- 同一级别使用标准缩写