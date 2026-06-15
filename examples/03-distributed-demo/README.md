# 03 - 分布式软总线示例

> **难度**: ⭐⭐⭐ 高级
> **技术栈**: 分布式软总线、设备发现、跨设备通信
> **学习目标**: 掌握鸿蒙的分布式能力

---

## 📖 项目简介

展示鸿蒙最核心的分布式能力：手机和平板之间的协同操作。

### 核心功能

- ✅ 自动发现同账号下的其他设备
- ✅ 跨设备发送消息
- ✅ 跨设备同步数据
- ✅ 分布式文件共享

---

## 🎯 效果展示

```
手机端:                      平板端:
┌──────────────┐           ┌──────────────┐
│ 已连接设备:   │           │ 已连接设备:   │
│ □ iPad       │           │ ☑ iPhone     │
│              │  <----->  │              │
│ 发送消息:     │           │ 收到消息:     │
│ Hello!       │           │ Hello!       │
└──────────────┘           └──────────────┘
```

---

## 💻 核心代码

### 1. 设备发现

```typescript
// ✅ 可运行代码
import deviceManager from '@ohos.distributedDeviceManager'

// 获取设备管理器
let dmInstance = deviceManager.createDeviceManager('com.example.distributed')

// 发现设备
dmInstance.on('deviceFound', (device) => {
  console.log(`发现设备: ${device.deviceName}`)
  this.devices.push(device)
})

// 开始扫描
dmInstance.startDiscovering()
```

### 2. 跨设备通信

```typescript
// ✅ 可运行代码
import distributedKVStore from '@ohos.data.distributedKVStore'

// 创建分布式键值数据库
let kvStore = await distributedKVStore.createKVStore({
  bundleName: 'com.example.distributed',
  storeId: 'messages',
  securityLevel: distributedKVStore.SecurityLevel.S1
})

// 发送消息
await kvStore.put('message', 'Hello from Phone!')

// 监听消息
kvStore.on('dataChange', (data) => {
  console.log(`收到消息: ${data.updateEntries[0].value}`)
})
```

### 3. 跨设备启动Ability

```typescript
// ✅ 可运行代码
import featureAbility from '@ohos.ability.featureAbility'

// 在指定设备上启动Ability
await featureAbility.startAbility({
  deviceId: targetDevice.deviceId,  // 目标设备ID
  bundleName: 'com.example.distributed',
  abilityName: 'MainAbility',
  parameters: {
    message: 'Hello from remote device!'
  }
})
```

---

## 📚 相关文章

- [第02篇 - 5分钟了解鸿蒙分布式能力](../../docs/02-5分钟了解鸿蒙分布式能力.md)

---

## 🔧 运行要求

- **设备要求**: 至少2台鸿蒙设备（手机/平板/PC）
- **账号要求**: 所有设备登录同一华为账号
- **网络要求**: 所有设备在同一局域网

---

## 💡 下一步学习

- 📖 [04 - TaskPool并发示例](../04-taskpool-demo/README.md)
- 📚 [第33篇 - 鸿蒙工程结构剖析](../../docs/33-鸿蒙工程结构剖析.md)
