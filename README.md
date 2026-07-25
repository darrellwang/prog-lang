# prog-lang

多语言技术对比资料集，聚焦 **Java / C# (.NET) / Python / Go** 四大主流语言在工业级场景下的语法、规范与架构差异。

## 文档列表

| 文件 | 主题 |
| --- | --- |
| `languages_comparison.htm` | Java / C# / Python / Go 语法对比与示例 |
| `design_patterns_comparison.htm` | 四种语言的设计模式实现对比 |
| `naming_conventions_comparison.htm` | 命名规范最佳实践对比 |
| `rest_microservice_k8s_comparison.htm` | REST API 与微服务 K8s 部署对比 |
| `java_csharp_comparison1.htm` | Java 与 C# 语言特性对照 |
| `enterprise-architecture-guide.md` | 企业级系统架构选型指南（含 Java 深度选型与 K8s 原生架构） |
| `assets/comparison.css` | 所有对比文档共用的样式表（布局、四栏网格、代码高亮标记） |

## 内容概览

- **语法对比**：变量、控制流、集合、并发等核心语法的横向对照。
- **设计模式**：常见模式（工厂、单例、策略等）在四种语言中的惯用写法。
- **命名规范**：包/命名空间、类、方法、常量等的命名约定差异。
- **微服务与部署**：REST API 框架选型及在 Kubernetes 上的部署实践。
- **架构选型**：不同语言在企业级系统中的定位、优劣与适用场景。

## 使用方式

所有 `.htm` 文件共用 `assets/comparison.css`，除此之外无外部依赖；保持相对目录结构后直接用浏览器打开即可阅读；`enterprise-architecture-guide.md` 可用任意 Markdown 阅读器查看。

各页面仅通过覆盖少量 CSS 变量（如 `--h1-size`、`--cell-pad`）微调排版密度，样式改动请优先修改共享样式表。

## 许可证

仅供学习与技术交流使用。
