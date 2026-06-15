# 04 - TaskPool 并发示例

> **难度**: ⭐⭐ 进阶
> **技术栈**: TaskPool、并发任务、图片处理
> **学习目标**: 掌握轻量级并发编程

---

## 📖 项目简介

使用 TaskPool 实现图片批量处理，展示鸿蒙的并发编程能力。

### 核心功能

- ✅ 批量处理多张图片
- ✅ 使用多线程加速处理
- ✅ 实时显示处理进度
- ✅ 取消正在进行的任务

---

## 💻 核心代码

### 1. 创建并发任务

```typescript
// ✅ 可运行代码
import taskpool from '@ohos.taskpool'

// 定义任务函数
@Concurrent
function processImage(imagePath: string): string {
  // 图片处理逻辑（模拟）
  console.log(`Processing ${imagePath}...`)
  return `processed_${imagePath}`
}

// 执行任务
let task = new taskpool.Task(processImage, 'image1.jpg')
let result = await taskpool.execute(task)
console.log(`Result: ${result}`)
```

### 2. 批量任务处理

```typescript
// ✅ 可运行代码
let images = ['img1.jpg', 'img2.jpg', 'img3.jpg', 'img4.jpg']

// 创建任务组
let tasks = images.map(img => new taskpool.Task(processImage, img))

// 并行执行所有任务
let results = await Promise.all(
  tasks.map(task => taskpool.execute(task))
)

console.log(`处理完成: ${results.length} 张图片`)
```

### 3. 任务取消

```typescript
// ✅ 可运行代码
// 创建可取消的任务组
let taskGroup = new taskpool.TaskGroup()
tasks.forEach(task => taskGroup.addTask(task))

// 执行任务组
let groupId = await taskpool.execute(taskGroup)

// 取消任务
taskpool.cancel(groupId)
```

---

## 🔍 关键概念

### TaskPool vs Worker

| 特性 | TaskPool | Worker |
|------|----------|--------|
| 使用场景 | 短时任务 | 长时运行 |
| 线程管理 | 自动 | 手动 |
| 内存开销 | 低 | 高 |
| 创建销毁 | 快速 | 较慢 |

### @Concurrent 装饰器

```typescript
@Concurrent  // 标记函数可以并发执行
function heavyTask() { ... }
```

---

## 📚 相关文章

- [第23篇 - Actor并发模型深度解析](../../docs/23-Actor并发模型深度解析.md)
- [第24篇 - TaskPool轻量级任务并发](../../docs/24-TaskPool轻量级任务并发.md)
- [第28篇 - 并发编程调试与优化](../../docs/28-并发编程调试与优化.md)

---

## 💡 下一步学习

- 📖 [05 - Worker独立线程示例](../05-worker-demo/README.md)
- 📖 [06 - NAPI图像处理示例](../06-napi-demo/README.md)
