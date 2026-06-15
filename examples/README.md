# 🎯 示例项目索引

> **配套代码示例** - 10个完整的鸿蒙应用示例项目

---

## 📋 项目列表

### ⭐ 入门级

| 项目 | 难度 | 技术栈 | 说明 |
|------|------|--------|------|
| [01-hello-world](01-hello-world/) | ⭐ | @Entry、@Component | 第一个鸿蒙应用 |

### ⭐⭐ 进阶级

| 项目 | 难度 | 技术栈 | 说明 |
|------|------|--------|------|
| [02-state-management-cart](02-state-management-cart/) | ⭐⭐ | @State、@Prop、@Link | 购物车状态管理 |
| [04-taskpool-demo](04-taskpool-demo/) | ⭐⭐ | TaskPool | 图片批量处理 |
| [05-worker-demo](05-worker-demo/) | ⭐⭐ | Worker | 独立线程计算 |
| [07-decorator-demo](07-decorator-demo/) | ⭐⭐ | 28种装饰器 | 装饰器系统 |
| [09-network-demo](09-network-demo/) | ⭐⭐ | HTTP | 网络请求封装 |

### ⭐⭐⭐ 高级

| 项目 | 难度 | 技术栈 | 说明 |
|------|------|--------|------|
| [03-distributed-demo](03-distributed-demo/) | ⭐⭐⭐ | 分布式软总线 | 多设备协同 |
| [08-form-demo](08-form-demo/) | ⭐⭐⭐ | 表单验证 | 复杂表单系统 |
| [10-theme-demo](10-theme-demo/) | ⭐⭐⭐ | AppStorage | 暗黑模式切换 |

### ⭐⭐⭐⭐ 专家级

| 项目 | 难度 | 技术栈 | 说明 |
|------|------|--------|------|
| [06-napi-demo](06-napi-demo/) | ⭐⭐⭐⭐ | NAPI、C++ | 图像处理 |

---

## 🎓 学习路径

### 路径1: 快速入门 (1周)
```
01 → 02 → 07 → 09
```
掌握基础开发和状态管理

### 路径2: 全面学习 (2-3周)
```
01 → 02 → 04 → 05 → 07 → 08 → 09 → 10
```
掌握主要开发技能

### 路径3: 高级特性 (1-2周)
```
03 → 04 → 05 → 06
```
掌握分布式、并发、NAPI

---

## 🚀 运行要求

### 开发环境
- **DevEco Studio**: 4.0+
- **SDK版本**: HarmonyOS NEXT API 12+
- **操作系统**: Windows 10+ / macOS 10.15+ / Ubuntu 18.04+

### 运行设备
- **模拟器**: Phone / Tablet 模拟器
- **真机**: 华为/荣耀 HarmonyOS NEXT 设备

---

## 📁 项目结构说明

每个示例项目都包含：

```
xx-project-name/
├── README.md              # 项目说明文档
├── entry/                 # 应用主模块
│   └── src/
│       └── main/
│           ├── ets/       # ArkTS代码
│           │   ├── pages/ # 页面代码
│           │   ├── components/ # 组件
│           │   └── models/ # 数据模型
│           └── resources/ # 资源文件
└── oh-package.json5       # 依赖配置
```

---

## 💡 使用建议

### 1. 按顺序学习
建议从 01 开始，循序渐进掌握各个概念。

### 2. 动手实践
不仅要看代码，更要自己运行、修改、扩展。

### 3. 对照文档
每个示例都关联了相关文章，建议配合阅读。

### 4. 完成练习
每个README都有扩展练习，完成练习巩固知识。

---

## 🐛 常见问题

### Q1: 示例项目无法运行？

**检查清单**:
- ✅ DevEco Studio 版本是否为 4.0+
- ✅ SDK 版本是否为 API 12+
- ✅ 签名配置是否正确
- ✅ 依赖是否完整安装

### Q2: 如何导入示例项目？

```bash
1. 打开 DevEco Studio
2. File → Open
3. 选择示例项目目录
4. 等待项目同步完成
5. 配置签名
6. 点击 Run
```

### Q3: 代码报错怎么办？

```bash
1. 检查 SDK 版本是否匹配
2. 清理缓存: Build → Clean Project
3. 重新构建: Build → Rebuild Project
4. 查看 README 中的常见问题部分
```

---

## 📚 相关资源

- 📖 [文档目录](../docs/)
- 📋 [系列总览](../docs/00-系列总览-鸿蒙科普系列完全指南.md)
- 🏠 [仓库首页](../README.md)

---

**祝你学习愉快！🎉**

如有问题，欢迎提 [Issues](https://github.com/yourusername/harmonyos-tutorial/issues)
