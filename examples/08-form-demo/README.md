# 08 - 复杂表单示例

> **难度**: ⭐⭐⭐ 高级
> **技术栈**: 表单验证、自定义组件、状态管理
> **学习目标**: 构建企业级表单系统

---

## 📖 项目简介

一个完整的用户注册表单，包含多种验证规则和交互。

### 核心功能

- ✅ 实时表单验证
- ✅ 自定义验证规则
- ✅ 错误提示显示
- ✅ 表单提交与重置

---

## 💻 核心代码

### 1. 表单数据模型

```typescript
// ✅ 可运行代码
@Observed
class FormData {
  username: string = ''
  email: string = ''
  password: string = ''
  confirmPassword: string = ''
  phone: string = ''
  agreement: boolean = false
}

// 验证规则
class Validator {
  static validateEmail(email: string): string {
    const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    return regex.test(email) ? '' : '邮箱格式不正确'
  }

  static validatePassword(password: string): string {
    if (password.length < 8) {
      return '密码至少8位'
    }
    if (!/[A-Za-z]/.test(password) || !/[0-9]/.test(password)) {
      return '密码必须包含字母和数字'
    }
    return ''
  }

  static validatePhone(phone: string): string {
    const regex = /^1[3-9]\d{9}$/
    return regex.test(phone) ? '' : '手机号格式不正确'
  }
}
```

### 2. 表单输入组件

```typescript
// ✅ 可运行代码
@Component
struct FormInput {
  label: string = ''
  placeholder: string = ''
  @Link value: string
  @State errorMessage: string = ''
  validateFunc?: (value: string) => string
  inputType: InputType = InputType.Normal

  build() {
    Column({ space: 5 }) {
      // 标签
      Text(this.label)
        .fontSize(16)
        .fontWeight(FontWeight.Medium)

      // 输入框
      TextInput({ placeholder: this.placeholder })
        .type(this.inputType)
        .onChange((value: string) => {
          this.value = value
          // 实时验证
          if (this.validateFunc) {
            this.errorMessage = this.validateFunc(value)
          }
        })
        .borderColor(this.errorMessage ? '#ff4d4f' : '#d9d9d9')

      // 错误提示
      if (this.errorMessage) {
        Text(this.errorMessage)
          .fontSize(14)
          .fontColor('#ff4d4f')
      }
    }
    .alignItems(HorizontalAlign.Start)
    .width('100%')
  }
}
```

### 3. 注册表单页面

```typescript
// ✅ 可运行代码
@Entry
@Component
struct RegisterForm {
  @State formData: FormData = new FormData()
  @State isValid: boolean = false

  // 验证整个表单
  validateForm(): boolean {
    if (!this.formData.username) return false
    if (Validator.validateEmail(this.formData.email)) return false
    if (Validator.validatePassword(this.formData.password)) return false
    if (this.formData.password !== this.formData.confirmPassword) return false
    if (Validator.validatePhone(this.formData.phone)) return false
    if (!this.formData.agreement) return false
    return true
  }

  // 提交表单
  submitForm() {
    if (this.validateForm()) {
      console.log('表单提交:', JSON.stringify(this.formData))
      promptAction.showToast({ message: '注册成功!' })
    } else {
      promptAction.showToast({ message: '请检查表单' })
    }
  }

  build() {
    Scroll() {
      Column({ space: 20 }) {
        Text('用户注册')
          .fontSize(28)
          .fontWeight(FontWeight.Bold)

        // 用户名
        FormInput({
          label: '用户名',
          placeholder: '请输入用户名',
          value: $formData.username
        })

        // 邮箱
        FormInput({
          label: '邮箱',
          placeholder: '请输入邮箱',
          value: $formData.email,
          validateFunc: Validator.validateEmail,
          inputType: InputType.Email
        })

        // 密码
        FormInput({
          label: '密码',
          placeholder: '请输入密码(至少8位,含字母和数字)',
          value: $formData.password,
          validateFunc: Validator.validatePassword,
          inputType: InputType.Password
        })

        // 确认密码
        FormInput({
          label: '确认密码',
          placeholder: '请再次输入密码',
          value: $formData.confirmPassword,
          validateFunc: (value) => {
            return value === this.formData.password ? '' : '两次密码不一致'
          },
          inputType: InputType.Password
        })

        // 手机号
        FormInput({
          label: '手机号',
          placeholder: '请输入手机号',
          value: $formData.phone,
          validateFunc: Validator.validatePhone,
          inputType: InputType.PhoneNumber
        })

        // 同意协议
        Row({ space: 8 }) {
          Checkbox()
            .select(this.formData.agreement)
            .onChange((value: boolean) => {
              this.formData.agreement = value
            })

          Text('我已阅读并同意《用户协议》')
            .fontSize(14)
        }

        // 提交按钮
        Button('注册')
          .width('100%')
          .height(50)
          .fontSize(18)
          .backgroundColor('#1890ff')
          .enabled(this.validateForm())
          .onClick(() => this.submitForm())
      }
      .width('90%')
      .padding(20)
    }
    .width('100%')
    .height('100%')
    .backgroundColor('#f5f5f5')
  }
}
```

---

## 🔍 关键技术点

### 1. 实时验证

```typescript
.onChange((value: string) => {
  this.errorMessage = this.validateFunc(value)
})
```

### 2. 表单状态联动

```typescript
.enabled(this.validateForm())  // 按钮启用状态
```

### 3. 自定义组件复用

```typescript
FormInput({
  label: '邮箱',
  value: $formData.email,
  validateFunc: Validator.validateEmail
})
```

---

## 📚 相关文章

- [第06篇 - 面向对象编程实战](../../docs/06-面向对象编程实战.md)
- [第17篇 - 声明式UI与ArkUI架构](../../docs/17-声明式UI与ArkUI架构.md)

---

## 💡 下一步学习

- 📖 [09 - 网络请求示例](../09-network-demo/README.md)
- 📖 [10 - 主题切换示例](../10-theme-demo/README.md)
