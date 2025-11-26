# 跨文件链接规范指南

## 🔗 链接格式标准

### 1. 内部链接格式
```markdown
→ see [[目标文件路径]]
→ [[目标文件路径|显示文本]]
→ [[02-Topics/python/asyncio.md|Python异步编程]]
```

### 2. 双向链接原则
- **Daily → Topic**: 从每日笔记链接到主题学习
- **Topic → Daily**: 主题文件顶部标注来源Daily笔记
- **Topic ↔ Code**: 主题与实践代码相互链接
- **Code → Topic**: 代码文件链接到相关主题

## 📋 具体链接规范

### Daily 笔记中的链接
```markdown
# 2025-11-26

## 📚 学习内容
### Python异步编程
- **相关主题**: → see [[02-Topics/python/asyncio.md]]
- **代码示例**: → see [[03-Code/Snippets/python/async-example.py]]
- **实践项目**: → see [[03-Code/Labs/python-asyncio/]]

### React Hooks
- **概念学习**: → see [[02-Topics/react/hooks.md]]
- **相关代码**: → see [[03-Code/Snippets/react/use-effect.js]]
- **参考资料**: → see [[04-Resources/Papers/react-hooks-paper.md]]
```

### Topic 文件中的链接
```markdown
# Python异步编程

> 出处：Daily/2025-11-26, Daily/2025-11-27

## 🔗 相关链接
### Daily笔记来源
- [[01-Daily/2025-11-26.md]] - 首次学习asyncio基础
- [[01-Daily/2025-11-27.md]] - 深入学习asyncio高级特性

### 相关主题
- [[02-Topics/python/coroutines.md]] - 协程基础
- [[02-Topics/python/event-loop.md]] - 事件循环

### 代码示例
- [[03-Code/Snippets/python/async-basic.py]] - 基础示例
- [[03-Code/Snippets/python/async-server.py]] - 服务器示例
- [[03-Code/Labs/python-asyncio-web-server/]] - 实验项目

### 参考资料
- [[04-Resources/Books/python-async-book.md]] - 专业书籍
- [[04-Resources/Links/python-docs.md]] - 官方文档链接
```

### Code 文件中的链接
```markdown
# Python: Asyncio基础示例

## 描述
这个代码片段展示了Python asyncio的基本用法，包括事件循环、协程定义和执行。

## 相关主题
→ [[02-Topics/python/asyncio.md]]

## 相关示例
- [[03-Code/Snippets/python/async-server.py]] - 服务器示例
- [[03-Code/Snippets/python/async-client.py]] - 客户端示例
```

## 🏷️ 链接标签规范

### 自动标签匹配
当创建链接时，确保目标文件的标签包含相关内容：

```markdown
学习 #lang/python/asyncio 时：
→ see [[02-Topics/python/asyncio.md]]  # 该文件应包含 #lang/python/asyncio 标签
→ see [[03-Code/Snippets/python/async-basic.py]]  # 代码文件也应相关标签
```

### 一致性检查
- 使用 `python scripts/scan-links.py` 检查链接完整性
- 使用 `python scripts/build-index.py` 生成链接地图
- 确保所有链接都有对应的文件

## 🔄 链接维护策略

### 1. 创建链接时的检查清单
- [ ] 目标文件是否存在
- [ ] 路径是否正确
- [ ] 链接文本是否准确
- [ ] 是否需要双向链接

### 2. 定期维护任务
- **每周**: 运行链接完整性检查
- **每月**: 更新过时的链接
- **每季度**: 重新组织相关链接结构

### 3. 链接更新流程
当移动或重命名文件时：
1. 搜索所有指向该文件的链接
2. 更新所有引用
3. 验证新链接的有效性

## 🛠️ 链接自动化脚本

### 检查链接完整性
```bash
# 检查所有链接是否有效
python scripts/check-links.py --fix

# 检查特定目录的链接
python scripts/check-links.py --dir 02-Topics --verbose
```

### 自动生成链接
```bash
# 基于标签自动生成相关链接
python scripts/auto-link.py --tag "#lang/python" --source-dir 01-Daily --target-dir 02-Topics

# 生成链接报告
python scripts/link-report.py --format markdown --output link-report.md
```

### 批量更新链接
```bash
# 重命名文件后更新所有链接
python scripts/rename-links.py --old-path "02-Topics/old-name.md" --new-path "02-Topics/new-name.md"

# 移动目录后更新链接
python scripts/move-links.py --old-dir "03-Code/OldFolder" --new-dir "03-Code/NewFolder"
```

## 📊 链接分析

### 链接统计
```bash
# 统计链接数量和类型
python scripts/link-stats.py --summary

# 分析链接热度（被引用最多的文件）
python scripts/link-stats.py --most-referenced --limit 10
```

### 链接可视化
```bash
# 生成链接关系图
python scripts/link-graph.py --format svg --output link-graph.svg

# 生成特定主题的链接网络
python scripts/link-graph.py --tag "#lang/python" --cluster-by-directory
```

## ⚡ 最佳实践

### 1. 链接创建原则
- **及时性**: 学习时立即创建相关链接
- **准确性**: 确保链接指向最相关的内容
- **双向性**: 重要概念应建立双向链接
- **层次性**: 从具体到抽象，从简单到复杂

### 2. 链接文本规范
```markdown
✅ 好的链接文本：
→ see [[02-Topics/python/asyncio.md|Python异步编程]]
→ [[03-Code/Labs/react-form-validation/|React表单验证项目]]

❌ 避免的链接文本：
→ see [[02-Topics/python/asyncio.md|点击这里]]
→ [[some-file.md|文件]]
```

### 3. 链接密度控制
- 每个段落建议不超过3-4个链接
- 优先链接最重要、最相关的资源
- 避免过度链接影响阅读体验

### 4. 链接分组
```markdown
## 🔗 相关资源
### 理论学习
- [[02-Topics/python/asyncio.md|异步编程理论]]
- [[02-Topics/python/event-loop.md|事件循环机制]]

### 实践代码
- [[03-Code/Labs/python-asyncio-web-server/|Web服务器项目]]
- [[03-Code/Snippets/python/async-examples.py|常用代码片段]]

### 参考资料
- [[04-Resources/Books/python-async-book.md|《Python异步编程》]]
- [[04-Resources/Links/python-docs.md|官方文档]]
```

## 🔍 链接搜索技巧

### 按标签搜索链接
```bash
# 搜索包含特定标签的所有文件及其链接
python scripts/scan-tags.py #lang/python --with-links

# 查找未链接的孤立文件
python scripts/find-orphaned-files.py --suggest-links
```

### 按链接类型搜索
```markdown
# 在笔记中搜索特定类型的链接
- "→ see \[\[02-Topics"  # 所有指向主题的链接
- "→ \[\[03-Code"        # 所有指向代码的链接
```

## 📈 链接效果评估

### 链接质量指标
- **完整性**: 链接目标是否存在
- **相关性**: 链接内容是否与上下文相关
- **时效性**: 链接内容是否仍然有效
- **双向性**: 是否有反向链接

### 改进建议
1. **定期审计**: 每月检查链接质量
2. **用户反馈**: 记录哪些链接最有用
3. **自动化**: 使用脚本减少手工维护
4. **持续优化**: 根据使用情况调整链接结构

通过遵循这些链接规范，可以构建一个高质量、易于维护的知识网络，让学习内容之间形成有机的连接。