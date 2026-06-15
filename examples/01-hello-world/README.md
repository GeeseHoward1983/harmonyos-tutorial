# 01 - Hello World

> **难度**: ⭐ 入门级
> **技术栈**: ArkUI基础、@Entry、@Component
> **学习目标**: 理解鸿蒙应用的基本结构

---

## 📖 项目简介

这是你的第一个鸿蒙应用！通过这个示例，你将学会：

- ✅ 如何创建鸿蒙应用
- ✅ 理解 `@Entry` 和 `@Component` 装饰器
- ✅ 使用基础UI组件（Text、Button、Column）
- ✅ 处理简单的点击事件

---

## 🎯 效果展示

```
┌─────────────────┐
│  Hello HarmonyOS │
│                  │
│  [点击我]        │
│                  │
│  点击次数: 0     │
└─────────────────┘
```

---

## 📁 项目结构

```
01-hello-world/
├── entry/
│   └── src/
│       └── main/
│           ├── ets/
│           │   ├── entryability/
│           │   │   └── EntryAbility.ets
│           │   └── pages/
│           │       └── Index.ets           # 主页面
│           ├── resources/                   # 资源文件
│           └── module.json5                # 模块配置
├── oh-package.json5                        # 依赖配置
└── README.md
```

---

## 💻 核心代码

### Index.ets - 主页面

```typescript
// ✅ 可运行代码
@Entry
@Component
struct Index {
  // 使用 @State 装饰器声明状态变量
  @State message: string = 'Hello HarmonyOS'
  @State clickCount: number = 0

  build() {
    Column({ space: 20 }) {
      // 显示消息
      Text(this.message)
        .fontSize(30)
        .fontWeight(FontWeight.Bold)
        .fontColor('#1890ff')

      // 点击按钮
      Button('点击我')
        .fontSize(20)
        .width(200)
        .height(50)
        .onClick(() => {
          // 点击事件处理
          this.clickCount++
          console.log(`按钮被点击了 ${this.clickCount} 次`)
        })

      // 显示点击次数
      Text(`点击次数: ${this.clickCount}`)
        .fontSize(20)
        .fontColor('#666')
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .backgroundColor('#f5f5f5')
  }
}
```

---

## 🚀 运行步骤

### 1. 导入项目

1. 打开 **DevEco Studio**
2. 选择 **File → Open**
3. 选择 `01-hello-world` 目录
4. 等待项目同步完成

### 2. 配置签名

1. 点击 **File → Project Structure**
2. 选择 **Project → Signing Configs**
3. 勾选 **Automatically generate signature**

### 3. 运行应用

**方式1: 使用模拟器**
```bash
1. 点击顶部工具栏的 "Device Manager"
2. 创建一个 Phone 模拟器
3. 点击绿色的 "Run" 按钮
```

**方式2: 使用真机**
```bash
1. 手机开启开发者模式
2. 使用USB连接电脑
3. 选择你的设备
4. 点击 "Run" 按钮
```

---

## 🔍 关键概念

### 1. @Entry 装饰器

```typescript
@Entry  // 标记这是应用的入口页面
@Component
struct Index { ... }
```

- 每个应用至少有一个 `@Entry` 页面
- 应用启动时首先显示该页面

### 2. @Component 装饰器

```typescript
@Component  // 标记这是一个自定义组件
struct Index { ... }
```

- 所有自定义UI组件都需要 `@Component` 装饰器
- 必须包含 `build()` 方法

### 3. @State 装饰器

```typescript
@State message: string = 'Hello'  // 状态变量
```

- `@State` 修饰的变量是响应式的
- 变量改变时，UI会自动更新

### 4. build() 方法

```typescript
build() {
  Column() { ... }  // 返回UI结构
}
```

- 定义组件的UI结构
- 使用声明式语法
- 必须返回一个UI组件

---

## 🎓 扩展练习

### 练习1: 修改文字颜色

将 "Hello HarmonyOS" 的颜色改为红色

<details>
<summary>查看答案</summary>

```typescript
Text(this.message)
  .fontColor('#ff0000')  // 改为红色
```
</details>

### 练习2: 添加重置按钮

添加一个按钮，点击后将计数器重置为0

<details>
<summary>查看答案</summary>

```typescript
Button('重置')
  .onClick(() => {
    this.clickCount = 0
  })
```
</details>

### 练习3: 双击变色

点击次数为偶数时显示蓝色，奇数时显示绿色

<details>
<summary>查看答案</summary>

```typescript
Text(`点击次数: ${this.clickCount}`)
  .fontColor(this.clickCount % 2 === 0 ? '#1890ff' : '#52c41a')
```
</details>

---

## 📚 相关文章

- [第01篇 - 鸿蒙到底是不是Android](../../docs/01-鸿蒙到底是不是Android.md)
- [第04篇 - ArkTS诞生记](../../docs/04-ArkTS诞生记.md)
- [第16篇 - 装饰器系统完全指南](../../docs/16-装饰器系统完全指南.md)
- [第37篇 - 环境搭建与HelloWorld](../../docs/37-环境搭建与HelloWorld.md)

---

## 🐛 常见问题

### Q1: 点击按钮没有反应？

**原因**: 可能是 `@State` 装饰器漏写了

**解决**: 确保 `clickCount` 前面有 `@State` 装饰器

```typescript
@State clickCount: number = 0  // ✅ 正确
clickCount: number = 0  // ❌ 错误 - UI不会更新
```

### Q2: 模拟器启动失败？

**原因**: 可能是内存不足或SDK版本不匹配

**解决**:
```bash
1. 关闭其他占用内存的应用
2. 检查 SDK 版本是否为 API 12+
3. 重启 DevEco Studio
```

### Q3: 编译报错 "Cannot find name 'Text'"？

**原因**: 可能是 SDK 配置问题

**解决**:
```bash
1. File → Project Structure
2. 检查 compileSdkVersion 是否为 12 或以上
3. 点击 "Sync Now" 重新同步
```

---

## 💡 下一步学习

恭喜你完成了第一个鸿蒙应用! 接下来可以:

1. 📖 学习 [02 - 状态管理购物车示例](../02-state-management-cart/README.md)
2. 📚 阅读 [第08篇 - 装饰器与响应式编程入门](../../docs/08-装饰器与响应式编程入门.md)
3. 🎯 尝试创建自己的界面

---

**Happy Coding! 🎉**
