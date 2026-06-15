# 07 - 装饰器系统示例

> **难度**: ⭐⭐ 进阶
> **技术栈**: 28种装饰器、状态管理
> **学习目标**: 全面掌握装饰器系统

---

## 📖 项目简介

一个综合示例，展示鸿蒙28种装饰器的实际应用。

### 核心装饰器

- ✅ @State / @Prop / @Link
- ✅ @Observed / @ObjectLink
- ✅ @Provide / @Consume
- ✅ @Watch / @Require
- ✅ @StorageLink / @LocalStorageLink

---

## 💻 核心代码

### 1. 组件装饰器

```typescript
// ✅ 可运行代码
@Entry          // 入口页面
@Component      // 自定义组件
@Preview        // 预览功能
struct DecoratorDemo {
  @State count: number = 0

  build() {
    Column() {
      Text(`Count: ${this.count}`)
    }
  }
}
```

### 2. 状态管理装饰器

```typescript
// ✅ 可运行代码
@Component
struct Parent {
  @State @Watch('onCountChange') count: number = 0

  onCountChange(newValue: number) {
    console.log(`Count changed to ${newValue}`)
  }

  build() {
    Column() {
      Child({ count: $count })  // @Link
    }
  }
}

@Component
struct Child {
  @Link count: number  // 双向绑定

  build() {
    Button('Increment')
      .onClick(() => this.count++)
  }
}
```

### 3. 全局状态装饰器

```typescript
// ✅ 可运行代码
// 1. 创建全局存储
PersistentStorage.persistProp('username', 'Guest')

// 2. 组件中使用
@Component
struct UserProfile {
  @StorageLink('username') username: string = ''

  build() {
    Text(`Welcome, ${this.username}`)
  }
}
```

---

## 📚 相关文章

- [第08篇 - 装饰器与响应式编程入门](../../docs/08-装饰器与响应式编程入门.md)
- [第16篇 - 装饰器系统完全指南](../../docs/16-装饰器系统完全指南.md)

---

## 💡 下一步学习

- 📖 [08 - 复杂表单示例](../08-form-demo/README.md)
- 📖 [09 - 网络请求示例](../09-network-demo/README.md)
