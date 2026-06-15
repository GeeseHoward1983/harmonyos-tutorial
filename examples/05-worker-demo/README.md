# 05 - Worker 独立线程示例

> **难度**: ⭐⭐ 进阶
> **技术栈**: Worker、独立线程、消息传递
> **学习目标**: 掌握独立线程管理

---

## 📖 项目简介

使用 Worker 创建独立线程，处理大数据量计算任务。

### 核心功能

- ✅ 创建独立Worker线程
- ✅ 主线程与Worker线程通信
- ✅ 大数据量计算（不阻塞UI）
- ✅ 处理进度实时反馈

---

## 💻 核心代码

### 1. 创建Worker

```typescript
// ✅ 可运行代码 - 主线程
import worker from '@ohos.worker'

// 创建Worker实例
const workerInstance = new worker.ThreadWorker('workers/DataProcessor.ts')

// 监听Worker消息
workerInstance.onmessage = (e) => {
  console.log(`Worker返回: ${e.data}`)
  this.result = e.data
}

// 发送消息给Worker
workerInstance.postMessage({ type: 'calculate', data: [1, 2, 3, 4, 5] })
```

### 2. Worker线程代码

```typescript
// ✅ 可运行代码 - workers/DataProcessor.ts
import worker from '@ohos.worker'

const parentPort = worker.workerPort

// 监听主线程消息
parentPort.onmessage = (e) => {
  const { type, data } = e.data

  if (type === 'calculate') {
    // 执行耗时计算
    const result = data.reduce((sum, num) => sum + num, 0)

    // 返回结果给主线程
    parentPort.postMessage(result)
  }
}
```

### 3. 销毁Worker

```typescript
// ✅ 可运行代码
// 使用完毕后销毁Worker
workerInstance.terminate()
```

---

## 🔍 关键概念

### Worker生命周期

```
创建 → 通信 → 销毁
 ↓      ↓      ↓
new   post   terminate
Worker Message
```

### 消息传递机制

- **postMessage()**: 发送消息
- **onmessage**: 接收消息
- **onerror**: 错误处理

---

## 📚 相关文章

- [第25篇 - Worker独立线程管理](../../docs/25-Worker独立线程管理.md)
- [第26篇 - 数据传递机制详解](../../docs/26-数据传递机制详解.md)
- [第29篇 - 并发编程最佳实践](../../docs/29-并发编程最佳实践.md)

---

## 💡 下一步学习

- 📖 [06 - NAPI图像处理示例](../06-napi-demo/README.md)
- 📖 [07 - 装饰器系统示例](../07-decorator-demo/README.md)
