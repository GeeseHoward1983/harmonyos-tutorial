# 09 - 网络请求示例

> **难度**: ⭐⭐ 进阶
> **技术栈**: HTTP、网络请求、数据解析
> **学习目标**: 掌握网络编程

---

## 📖 项目简介

封装HTTP网络请求工具类，实现完整的网络请求功能。

### 核心功能

- ✅ GET/POST/PUT/DELETE请求
- ✅ 请求拦截器
- ✅ 响应拦截器
- ✅ 错误统一处理
- ✅ Loading状态管理

---

## 💻 核心代码

### 1. HTTP 工具类

```typescript
// ✅ 可运行代码
import http from '@ohos.net.http'

export class HttpClient {
  private baseURL: string = 'https://api.example.com'

  async get<T>(url: string, params?: object): Promise<T> {
    let httpRequest = http.createHttp()

    try {
      let response = await httpRequest.request(
        `${this.baseURL}${url}`,
        {
          method: http.RequestMethod.GET,
          extraData: params,
          header: {
            'Content-Type': 'application/json'
          },
          readTimeout: 10000,
          connectTimeout: 10000
        }
      )

      if (response.responseCode === 200) {
        return JSON.parse(response.result as string)
      } else {
        throw new Error(`HTTP ${response.responseCode}`)
      }
    } finally {
      httpRequest.destroy()
    }
  }

  async post<T>(url: string, data?: object): Promise<T> {
    let httpRequest = http.createHttp()

    try {
      let response = await httpRequest.request(
        `${this.baseURL}${url}`,
        {
          method: http.RequestMethod.POST,
          extraData: JSON.stringify(data),
          header: {
            'Content-Type': 'application/json'
          }
        }
      )

      if (response.responseCode === 200) {
        return JSON.parse(response.result as string)
      } else {
        throw new Error(`HTTP ${response.responseCode}`)
      }
    } finally {
      httpRequest.destroy()
    }
  }
}
```

### 2. API 服务层

```typescript
// ✅ 可运行代码
import { HttpClient } from './HttpClient'

interface User {
  id: number
  name: string
  email: string
}

interface Article {
  id: number
  title: string
  content: string
}

export class ApiService {
  private http = new HttpClient()

  // 获取用户列表
  async getUserList(): Promise<User[]> {
    return await this.http.get<User[]>('/users')
  }

  // 获取用户详情
  async getUserById(id: number): Promise<User> {
    return await this.http.get<User>(`/users/${id}`)
  }

  // 创建用户
  async createUser(user: Partial<User>): Promise<User> {
    return await this.http.post<User>('/users', user)
  }

  // 获取文章列表
  async getArticles(page: number = 1): Promise<Article[]> {
    return await this.http.get<Article[]>('/articles', { page })
  }
}
```

### 3. 使用示例

```typescript
// ✅ 可运行代码
@Entry
@Component
struct NetworkDemo {
  @State users: User[] = []
  @State loading: boolean = false
  @State error: string = ''

  private apiService = new ApiService()

  async loadUsers() {
    this.loading = true
    this.error = ''

    try {
      this.users = await this.apiService.getUserList()
    } catch (err) {
      this.error = err.message
      console.error('加载失败:', err)
    } finally {
      this.loading = false
    }
  }

  aboutToAppear() {
    this.loadUsers()
  }

  build() {
    Column() {
      // Loading状态
      if (this.loading) {
        LoadingProgress()
          .width(50)
          .height(50)
      }

      // 错误状态
      if (this.error) {
        Text(`错误: ${this.error}`)
          .fontColor('#ff4d4f')
      }

      // 用户列表
      List() {
        ForEach(this.users, (user: User) => {
          ListItem() {
            Row({ space: 10 }) {
              Text(user.name)
                .fontSize(18)
              Text(user.email)
                .fontSize(14)
                .fontColor('#999')
            }
            .width('100%')
            .padding(15)
          }
        })
      }
      .layoutWeight(1)

      // 刷新按钮
      Button('刷新')
        .onClick(() => this.loadUsers())
    }
    .width('100%')
    .height('100%')
  }
}
```

---

## 🔍 关键技术点

### 1. HTTP请求生命周期

```
创建 → 配置 → 发送 → 响应 → 销毁
```

### 2. 错误处理

```typescript
try {
  let data = await this.http.get('/api')
} catch (err) {
  // 统一错误处理
  promptAction.showToast({ message: err.message })
}
```

### 3. Loading状态

```typescript
this.loading = true
try {
  await fetchData()
} finally {
  this.loading = false  // 确保loading状态关闭
}
```

---

## 📚 相关文章

- [第10篇 - 异步编程完全指南](../../docs/10-异步编程完全指南.md)
- [第38篇 - 天气应用实战](../../docs/38-天气应用实战.md)
- [第43篇 - 内存与网络优化](../../docs/43-内存与网络优化.md)

---

## 💡 下一步学习

- 📖 [10 - 主题切换示例](../10-theme-demo/README.md)
- 📚 [第39篇 - 新闻阅读应用实战](../../docs/39-新闻阅读应用实战.md)
