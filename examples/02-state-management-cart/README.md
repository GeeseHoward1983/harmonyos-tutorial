# 02 - 状态管理购物车

> **难度**: ⭐⭐ 进阶级
> **技术栈**: @State、@Prop、@Link、@ObjectLink、@Observed
> **学习目标**: 掌握状态管理的核心概念

---

## 📖 项目简介

一个完整的购物车应用，展示鸿蒙状态管理的最佳实践：

- ✅ 父子组件通信（@State + @Prop）
- ✅ 双向数据绑定（@Link）
- ✅ 对象状态管理（@Observed + @ObjectLink）
- ✅ 列表渲染与更新
- ✅ 计算属性实现

---

## 🎯 效果展示

```
┌────────────────────────────┐
│       购物车               │
├────────────────────────────┤
│ □ iPhone 15 Pro            │
│   ¥7999 × 1  [-] [+] [删除]│
├────────────────────────────┤
│ ☑ AirPods Pro 2            │
│   ¥1899 × 2  [-] [+] [删除]│
├────────────────────────────┤
│ □ MacBook Pro M3           │
│   ¥14999 × 1 [-] [+] [删除]│
├────────────────────────────┤
│ [全选] [删除选中]          │
│ 总计: ¥3798  [去结算]      │
└────────────────────────────┘
```

---

## 📁 项目结构

```
02-state-management-cart/
├── entry/
│   └── src/
│       └── main/
│           ├── ets/
│           │   ├── models/
│           │   │   └── CartItem.ets      # 数据模型
│           │   ├── components/
│           │   │   ├── CartItemView.ets  # 购物车项组件
│           │   │   └── CartSummary.ets   # 结算汇总组件
│           │   └── pages/
│           │       └── CartPage.ets      # 购物车页面
│           └── resources/
└── README.md
```

---

## 💻 核心代码

### 1. CartItem.ets - 数据模型

```typescript
// ✅ 可运行代码
// @Observed 装饰器让类的实例可以被观察
@Observed
export class CartItem {
  id: number
  name: string
  price: number
  quantity: number
  checked: boolean

  constructor(id: number, name: string, price: number, quantity: number = 1) {
    this.id = id
    this.name = name
    this.price = price
    this.quantity = quantity
    this.checked = false
  }

  // 计算单项总价
  get total(): number {
    return this.price * this.quantity
  }
}
```

### 2. CartItemView.ets - 购物车项组件

```typescript
// ✅ 可运行代码
import { CartItem } from '../models/CartItem'

@Component
export struct CartItemView {
  // @ObjectLink 用于观察对象的变化
  @ObjectLink item: CartItem
  // 删除回调函数
  onDelete?: () => void

  build() {
    Row({ space: 10 }) {
      // 复选框
      Checkbox()
        .select(this.item.checked)
        .onChange((value: boolean) => {
          this.item.checked = value  // 修改对象属性，UI自动更新
        })

      // 商品信息
      Column({ space: 5 }) {
        Text(this.item.name)
          .fontSize(18)
          .fontWeight(FontWeight.Medium)

        Row({ space: 10 }) {
          Text(`¥${this.item.price}`)
            .fontSize(16)
            .fontColor('#ff4d4f')

          // 数量控制
          Row({ space: 5 }) {
            Button('-')
              .width(30)
              .height(30)
              .fontSize(16)
              .onClick(() => {
                if (this.item.quantity > 1) {
                  this.item.quantity--
                }
              })

            Text(`${this.item.quantity}`)
              .fontSize(16)
              .width(40)
              .textAlign(TextAlign.Center)

            Button('+')
              .width(30)
              .height(30)
              .fontSize(16)
              .onClick(() => {
                this.item.quantity++
              })
          }

          // 删除按钮
          Button('删除')
            .fontSize(14)
            .backgroundColor('#ff4d4f')
            .onClick(() => {
              this.onDelete?.()
            })
        }
      }
      .alignItems(HorizontalAlign.Start)
      .layoutWeight(1)
    }
    .width('100%')
    .padding(15)
    .backgroundColor('#fff')
    .borderRadius(8)
  }
}
```

### 3. CartSummary.ets - 结算汇总组件

```typescript
// ✅ 可运行代码
import { CartItem } from '../models/CartItem'

@Component
export struct CartSummary {
  // @Link 创建双向数据绑定
  @Link items: CartItem[]
  @Link allChecked: boolean
  onCheckout?: () => void

  // 计算选中商品总价
  get totalPrice(): number {
    return this.items
      .filter(item => item.checked)
      .reduce((sum, item) => sum + item.total, 0)
  }

  // 计算选中商品数量
  get checkedCount(): number {
    return this.items.filter(item => item.checked).length
  }

  build() {
    Row({ space: 20 }) {
      // 全选
      Row({ space: 8 }) {
        Checkbox()
          .select(this.allChecked)
          .onChange((value: boolean) => {
            this.allChecked = value
            // 更新所有商品的选中状态
            this.items.forEach(item => {
              item.checked = value
            })
          })

        Text('全选')
          .fontSize(16)
      }

      Blank()  // 占位符，推动右侧内容到最右边

      // 删除选中
      Button('删除选中')
        .fontSize(14)
        .backgroundColor('#ff7875')
        .enabled(this.checkedCount > 0)
        .onClick(() => {
          // 删除选中的商品
          this.items = this.items.filter(item => !item.checked)
          this.allChecked = false
        })

      // 总价
      Text(`总计: ¥${this.totalPrice}`)
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
        .fontColor('#ff4d4f')

      // 结算按钮
      Button('去结算')
        .fontSize(16)
        .backgroundColor('#1890ff')
        .enabled(this.checkedCount > 0)
        .onClick(() => {
          this.onCheckout?.()
        })
    }
    .width('100%')
    .height(60)
    .padding({ left: 15, right: 15 })
    .backgroundColor('#fff')
    .shadow({ radius: 8, color: '#00000015', offsetY: -2 })
  }
}
```

### 4. CartPage.ets - 购物车页面

```typescript
// ✅ 可运行代码
import { CartItem } from '../models/CartItem'
import { CartItemView } from '../components/CartItemView'
import { CartSummary } from '../components/CartSummary'

@Entry
@Component
struct CartPage {
  // @State 管理页面状态
  @State cartItems: CartItem[] = [
    new CartItem(1, 'iPhone 15 Pro', 7999, 1),
    new CartItem(2, 'AirPods Pro 2', 1899, 2),
    new CartItem(3, 'MacBook Pro M3', 14999, 1),
    new CartItem(4, 'Apple Watch Series 9', 2999, 1),
    new CartItem(5, 'iPad Pro 11"', 6799, 1),
  ]

  @State allChecked: boolean = false

  build() {
    Column() {
      // 标题栏
      Row() {
        Text('购物车')
          .fontSize(24)
          .fontWeight(FontWeight.Bold)
      }
      .width('100%')
      .height(60)
      .padding({ left: 15, right: 15 })
      .backgroundColor('#fff')

      // 购物车列表
      List({ space: 10 }) {
        ForEach(this.cartItems, (item: CartItem, index: number) => {
          ListItem() {
            CartItemView({
              item: item,
              onDelete: () => {
                // 删除商品
                this.cartItems.splice(index, 1)
                // 如果全部删除，取消全选
                if (this.cartItems.length === 0) {
                  this.allChecked = false
                }
              }
            })
          }
        }, (item: CartItem) => item.id.toString())
      }
      .width('100%')
      .layoutWeight(1)
      .padding(15)
      .backgroundColor('#f5f5f5')

      // 结算汇总
      CartSummary({
        items: $cartItems,  // $ 语法创建双向绑定
        allChecked: $allChecked,
        onCheckout: () => {
          const checkedItems = this.cartItems.filter(item => item.checked)
          const total = checkedItems.reduce((sum, item) => sum + item.total, 0)

          AlertDialog.show({
            title: '确认结算',
            message: `已选择 ${checkedItems.length} 件商品\n总计: ¥${total}`,
            confirm: {
              value: '确认',
              action: () => {
                console.log('开始结算...')
              }
            },
            cancel: () => {
              console.log('取消结算')
            }
          })
        }
      })
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#f5f5f5')
  }
}
```

---

## 🔍 关键概念

### 1. @Observed + @ObjectLink

```typescript
// 模型类
@Observed
class CartItem { ... }

// 组件中使用
@Component
struct ItemView {
  @ObjectLink item: CartItem  // 观察对象变化
}
```

**作用**: 观察对象属性的变化，对象属性改变时UI自动更新

### 2. @State + @Prop

```typescript
// 父组件
@State items: CartItem[] = []

// 子组件
@Component
struct Child {
  @Prop item: CartItem  // 单向传递，不可修改
}
```

**作用**: 父组件向子组件传递数据，单向数据流

### 3. @Link

```typescript
// 父组件
@State count: number = 0

// 子组件
@Component
struct Child {
  @Link count: number  // 双向绑定，可修改
}

// 使用时
Child({ count: $count })  // $ 语法
```

**作用**: 创建双向数据绑定，子组件可以修改父组件的状态

### 4. ForEach 列表渲染

```typescript
ForEach(
  this.items,                    // 数据源
  (item: CartItem) => { ... },   // 渲染函数
  (item: CartItem) => item.id    // key生成器（可选）
)
```

**作用**: 渲染列表，提供唯一key优化性能

---

## 🎓 扩展练习

### 练习1: 添加商品

添加一个"添加商品"按钮，点击后添加新商品到购物车

<details>
<summary>查看答案</summary>

```typescript
Button('添加商品')
  .onClick(() => {
    const newId = Math.max(...this.cartItems.map(item => item.id)) + 1
    this.cartItems.push(new CartItem(newId, '新商品', 99, 1))
  })
```
</details>

### 练习2: 商品数量限制

限制每个商品最多购买10件

<details>
<summary>查看答案</summary>

```typescript
Button('+')
  .onClick(() => {
    if (this.item.quantity < 10) {
      this.item.quantity++
    } else {
      promptAction.showToast({ message: '最多购买10件' })
    }
  })
```
</details>

### 练习3: 本地存储

将购物车数据保存到本地存储，应用重启后恢复

<details>
<summary>查看答案</summary>

```typescript
import preferences from '@ohos.data.preferences'

// 保存
preferences.put('cartItems', JSON.stringify(this.cartItems))

// 读取
const data = await preferences.get('cartItems', '[]')
this.cartItems = JSON.parse(data as string)
```
</details>

---

## 📚 相关文章

- [第08篇 - 装饰器与响应式编程入门](../../docs/08-装饰器与响应式编程入门.md)
- [第16篇 - 装饰器系统完全指南](../../docs/16-装饰器系统完全指南.md)
- [第18篇 - 状态管理完全指南](../../docs/18-状态管理完全指南.md)
- [第19篇 - State与Prop最佳实践](../../docs/19-State与Prop最佳实践.md)
- [第20篇 - ObjectLink与Observed详解](../../docs/20-ObjectLink与Observed详解.md)

---

## 🐛 常见问题

### Q1: 修改对象属性UI不更新？

**原因**: 忘记使用 `@Observed` 和 `@ObjectLink`

```typescript
// ❌ 错误
class CartItem { ... }

// ✅ 正确
@Observed
class CartItem { ... }

@ObjectLink item: CartItem
```

### Q2: 列表删除后UI没更新？

**原因**: 直接修改数组元素，需要替换整个数组

```typescript
// ❌ 错误
this.items.splice(index, 1)

// ✅ 正确
this.items = this.items.filter((_, i) => i !== index)
```

### Q3: @Link 使用报错？

**原因**: 传递时忘记使用 `$` 语法

```typescript
// ❌ 错误
Child({ count: this.count })

// ✅ 正确
Child({ count: $count })
```

---

## 💡 下一步学习

1. 📖 学习 [03 - 分布式软总线示例](../03-distributed-demo/README.md)
2. 📚 阅读 [第21篇 - AppStorage与LocalStorage实战](../../docs/21-AppStorage与LocalStorage实战.md)
3. 🎯 尝试添加更多功能（搜索、排序、分类）

---

**Happy Coding! 🎉**
