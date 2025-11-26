# Tag Cheatsheet - 层级标签体系

## 🏗️ 标签层级规则
- **格式**: `#level1/level2/level3` (最多3级)
- **语言**: 英文小写，连字符分隔
- **缩写**: 使用标准技术缩写 (python, js, sql, http等)

## 💻 编程语言 (#lang/*)
```
#lang/python          # Python语言
├── #lang/python/basics      # Python基础
├── #lang/python/asyncio     # 异步编程
├── #lang/python/django      # Django框架
├── #lang/python/flask       # Flask框架
└── #lang/python/data-science # 数据科学

#lang/javascript      # JavaScript语言
├── #lang/js/es6            # ES6+语法
├── #lang/js/nodejs         # Node.js
├── #lang/js/typescript     # TypeScript
└── #lang/js/webassembly    # WebAssembly

#lang/java            # Java语言
├── #lang/java/spring       # Spring框架
├── #lang/java/spring-boot  # Spring Boot
└── #lang/java/jvm          # JVM相关

#lang/cpp             # C++语言
├── #lang/cpp/stl          # 标准模板库
├── #lang/cpp/modern-cpp   # 现代C++
└── #lang/cpp/boost        # Boost库

#lang/go              # Go语言
├── #lang/go/goroutines    # 协程
├── #lang/go/channels      # 通道
└── #lang/go/web           # Web开发

#lang/rust            # Rust语言
├── #lang/rust/ownership   # 所有权系统
├── #lang/rust/lifetimes   # 生命周期
└── #lang/rust/async       # 异步编程
```

## 🎯 框架与库 (#framework/*)
```
#framework/react      # React框架
├── #framework/react/hooks     # Hooks
├── #framework/react/redux     # Redux状态管理
├── #framework/react/nextjs    # Next.js
└── #framework/react/testing   # 测试

#framework/vue        # Vue框架
├── #framework/vue/vuex        # Vuex状态管理
├── #framework/vue/composition # Composition API
└── #framework/vue/nuxtjs      # Nuxt.js

#framework/django     # Django框架
├── #framework/django/models   # 模型
├── #framework/django/views    # 视图
├── #framework/django/rest     # DRF
└── #framework/django/admin    # 管理后台

#framework/flask      # Flask框架
├── #framework/flask/blueprints # 蓝图
├── #framework/flask/sqlalchemy # SQLAlchemy
└── #framework/flask/testing   # 测试
```

## 🗄️ 数据库 (#db/*)
```
#db/sql              # SQL数据库
├── #db/sql/mysql           # MySQL
├── #db/sql/postgresql      # PostgreSQL
├── #db/sql/sqlite          # SQLite
└── #db/sql/optimization    # SQL优化

#db/nosql            # NoSQL数据库
├── #db/nosql/mongodb       # MongoDB
├── #db/nosql/redis         # Redis
├── #db/nosql/elasticsearch # Elasticsearch
└── #db/nosql/cassandra     # Cassandra

#db/oracle            # Oracle数据库
#db/sqlserver         # SQL Server
```

## ☁️ 云服务与DevOps (#cloud/* & #devops/*)
```
#cloud/aws            # Amazon Web Services
├── #cloud/aws/ec2            # EC2虚拟机
├── #cloud/aws/s3             # S3存储
├── #cloud/aws/rds            # RDS数据库
├── #cloud/aws/lambda         # Lambda函数
└── #cloud/aws/cloudformation # 基础设施即代码

#cloud/gcp            # Google Cloud Platform
├── #cloud/gcp/compute       # Compute Engine
├── #cloud/gcp/storage       # Cloud Storage
└── #cloud/gcp/functions     # Cloud Functions

#devops/docker         # Docker容器
├── #devops/docker/dockerfile # Dockerfile
├── #devops/docker/compose    # Docker Compose
└── #devops/docker/network    # 网络

#devops/kubernetes    # Kubernetes编排
├── #devops/k8s/pods         # Pods
├── #devops/k8s/services     # Services
├── #devops/k8s/helm         # Helm包管理
└── #devops/k8s/monitoring   # 监控

#devops/ci-cd         # 持续集成/部署
├── #devops/ci-cd/github-actions # GitHub Actions
├── #devops/ci-cd/jenkins       # Jenkins
├── #devops/ci-cd/gitlab-ci     # GitLab CI
└── #devops/ci-cd/deployment    # 部署策略
```

## 🔢 算法与数据结构 (#algo/*)
```
#algo/array           # 数组算法
#algo/linked-list     # 链表
#algo/stack            # 栈
#algo/queue            # 队列
#algo/tree             # 树
├── #algo/tree/binary        # 二叉树
├── #algo/tree/bst           # 二叉搜索树
├── #algo/tree/avl           # AVL树
└── #algo/tree/segment       # 线段树

#algo/graph            # 图算法
├── #algo/graph/dfs          # 深度优先搜索
├── #algo/graph/bfs          # 广度优先搜索
├── #algo/graph/dijkstra      # Dijkstra算法
├── #algo/graph/floyd-warshall # Floyd-Warshall算法
└── #algo/graph/mst           # 最小生成树

#algo/dp               # 动态规划
├── #algo/dp/knapsack        # 背包问题
├── #algo/dp/lcs             # 最长公共子序列
└── #algo/dp/optimal         # 最优解

#algo/sort             # 排序算法
├── #algo/sort/quick          # 快速排序
├── #algo/sort/merge          # 归并排序
└── #algo/sort/heap           # 堆排序

#algo/search           # 搜索算法
├── #algo/search/binary       # 二分搜索
└── #algo/search/linear       # 线性搜索
```

## 🛠️ 工具与软件 (#tool/*)
```
#tool/git             # Git版本控制
├── #tool/git/branch        # 分支管理
├── #tool/git/merge         # 合并
├── #tool/git/rebase        # 变基
└── #tool/git/workflow      # 工作流

#tool/vscode          # VS Code编辑器
├── #tool/vscode/extensions  # 扩展
├── #tool/vscode/debugging   # 调试
└── #tool/vscode/shortcuts   # 快捷键

#tool/linux           # Linux系统
├── #tool/linux/shell        # Shell脚本
├── #tool/linux/networking   # 网络
└── #tool/linux/security     # 安全

#tool/windows         # Windows系统
#tool/mac             # macOS系统
```

## 📚 学习管理 (#learn/*)
```
#learn/theory         # 理论学习
#learn/practice       # 实践练习
#learn/project        # 项目经验
#learn/review         # 复习巩固
#learn/tutorial       # 教程学习
#learn/documentation  # 文档学习
#learn/hands-on       # 动手实践
#learn/pair-programming # 结对编程
#learn/video          # 视频学习
#learn/reading        # 阅读学习
```

## 📊 难度与级别 (#level/* & #priority/*)
```
#level/beginner       # 初级
#level/intermediate   # 中级
#level/advanced       # 高级
#level/expert         # 专家

#priority/high        # 高优先级
#priority/medium      # 中等优先级
#priority/low         # 低优先级

#difficulty/easy      # 简单
#difficulty/medium    # 中等
#difficulty/hard      # 困难
#difficulty/challenge # 挑战
```

## 📈 状态与进度 (#status/*)
```
#status/todo          # 待完成
#status/in-progress   # 进行中
#status/completed     # 已完成
#status/archived      # 已归档
#status/blocked       # 被阻塞
#status/review        # 待审查
```

## 🕒 时间管理 (#time/*)
```
#time/daily           # 每日任务
#time/weekly          # 每周任务
#time/monthly         # 每月任务
#time/quarterly       # 每季度任务
#time/yearly          # 每年任务
```

## 🧠 思维与方法 (#thinking/*)
```
#thinking/debugging     # 调试思维
#thinking/problem-solving # 问题解决
#thinking/algorithmic   # 算法思维
#thinking/system-design  # 系统设计
#thinking/refactoring    # 重构思维
#thinking/design-pattern # 设计模式
```

## 📖 资源类型 (#resource/*)
```
#resource/book        # 书籍
#resource/paper       # 论文
#resource/course      # 课程
#resource/tutorial    # 教程
#resource/documentation # 文档
#resource/blog        # 博客
#resource/video       # 视频
#resource/podcast     # 播客
```

## 🏷️ 使用示例

### 组合使用
```markdown
学习Python异步编程：
#lang/python/asyncio #level/intermediate #learn/practice #status/in-progress

React Hooks练习：
#framework/react/hooks #lang/javascript #learn/hands-on #difficulty/medium

算法学习：
#algo/dp #level/advanced #learn/theory #priority/high

项目开发：
#project/web-app #framework/react #db/sql #devops/docker #status/in-progress
```

### 标签统计
- 使用 `python scripts/scan-tags.py #lang/python` 搜索所有Python相关内容
- 使用 `python scripts/stats.py --tag-filter #framework/react` 生成React学习统计
- 使用 `python scripts/sync-topics.py --tag #lang/python` 自动抽取Python主题