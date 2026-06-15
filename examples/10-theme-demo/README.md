# 10 - 主题切换示例

> **难度**: ⭐⭐⭐ 高级
> **技术栈**: AppStorage、LocalStorage、动态主题
> **学习目标**: 实现暗黑模式与主题系统

---

## 📖 项目简介

一个完整的主题切换系统，支持亮色/暗色/自定义主题。

### 核心功能

- ✅ 亮色/暗色模式切换
- ✅ 主题持久化存储
- ✅ 全局主题状态管理
- ✅ 平滑过渡动画

---

## 💻 核心代码

### 1. 主题数据模型

```typescript
// ✅ 可运行代码
export enum ThemeMode {
  Light = 'light',
  Dark = 'dark'
}

export class Theme {
  // 背景色
  backgroundColor: string
  // 文字颜色
  textColor: string
  // 主题色
  primaryColor: string
  // 卡片背景色
  cardColor: string
  // 边框颜色
  borderColor: string

  static readonly LightTheme = new Theme(
    '#ffffff',  // 背景
    '#000000',  // 文字
    '#1890ff',  // 主题色
    '#f5f5f5',  // 卡片
    '#d9d9d9'   // 边框
  )

  static readonly DarkTheme = new Theme(
    '#1a1a1a',  // 背景
    '#ffffff',  // 文字
    '#177ddc',  // 主题色
    '#262626',  // 卡片
    '#434343'   // 边框
  )

  constructor(bg: string, text: string, primary: string, card: string, border: string) {
    this.backgroundColor = bg
    this.textColor = text
    this.primaryColor = primary
    this.cardColor = card
    this.borderColor = border
  }
}
```

### 2. 主题管理器

```typescript
// ✅ 可运行代码
import preferences from '@ohos.data.preferences'

export class ThemeManager {
  private static instance: ThemeManager
  private currentTheme: ThemeMode = ThemeMode.Light

  static getInstance(): ThemeManager {
    if (!ThemeManager.instance) {
      ThemeManager.instance = new ThemeManager()
    }
    return ThemeManager.instance
  }

  // 加载主题
  async loadTheme(): Promise<ThemeMode> {
    try {
      let prefs = await preferences.getPreferences(getContext(), 'theme_prefs')
      let theme = await prefs.get('current_theme', ThemeMode.Light)
      this.currentTheme = theme as ThemeMode
      return this.currentTheme
    } catch (err) {
      console.error('加载主题失败:', err)
      return ThemeMode.Light
    }
  }

  // 保存主题
  async saveTheme(theme: ThemeMode) {
    try {
      let prefs = await preferences.getPreferences(getContext(), 'theme_prefs')
      await prefs.put('current_theme', theme)
      await prefs.flush()
      this.currentTheme = theme
    } catch (err) {
      console.error('保存主题失败:', err)
    }
  }

  // 切换主题
  async toggleTheme() {
    let newTheme = this.currentTheme === ThemeMode.Light
      ? ThemeMode.Dark
      : ThemeMode.Light
    await this.saveTheme(newTheme)
    return newTheme
  }

  // 获取当前主题配置
  getCurrentTheme(): Theme {
    return this.currentTheme === ThemeMode.Light
      ? Theme.LightTheme
      : Theme.DarkTheme
  }
}
```

### 3. 主题应用示例

```typescript
// ✅ 可运行代码
@Entry
@Component
struct ThemeDemo {
  @StorageLink('currentTheme') @Watch('onThemeChange') themeMode: ThemeMode = ThemeMode.Light
  @State theme: Theme = Theme.LightTheme

  private themeManager = ThemeManager.getInstance()

  async aboutToAppear() {
    // 加载保存的主题
    let savedTheme = await this.themeManager.loadTheme()
    AppStorage.setOrCreate('currentTheme', savedTheme)
    this.theme = this.themeManager.getCurrentTheme()
  }

  // 主题变化监听
  onThemeChange() {
    this.theme = this.themeManager.getCurrentTheme()
  }

  // 切换主题
  async switchTheme() {
    let newTheme = await this.themeManager.toggleTheme()
    AppStorage.set('currentTheme', newTheme)
  }

  build() {
    Column({ space: 20 }) {
      // 标题栏
      Row({ space: 10 }) {
        Text('主题切换示例')
          .fontSize(24)
          .fontWeight(FontWeight.Bold)
          .fontColor(this.theme.textColor)

        Blank()

        // 主题切换按钮
        Button(this.themeMode === ThemeMode.Light ? '🌙 暗色' : '☀️ 亮色')
          .backgroundColor(this.theme.primaryColor)
          .onClick(() => this.switchTheme())
      }
      .width('100%')
      .padding(15)

      // 内容区域
      Column({ space: 15 }) {
        // 卡片1
        Column({ space: 10 }) {
          Text('卡片标题')
            .fontSize(18)
            .fontWeight(FontWeight.Medium)
            .fontColor(this.theme.textColor)

          Text('这是卡片内容，展示主题色效果')
            .fontSize(14)
            .fontColor(this.theme.textColor)
            .opacity(0.7)
        }
        .alignItems(HorizontalAlign.Start)
        .width('100%')
        .padding(15)
        .backgroundColor(this.theme.cardColor)
        .borderRadius(8)
        .border({ width: 1, color: this.theme.borderColor })

        // 卡片2
        Column({ space: 10 }) {
          Text('动态主题效果')
            .fontSize(18)
            .fontColor(this.theme.primaryColor)

          Row({ space: 10 }) {
            Button('按钮1')
              .backgroundColor(this.theme.primaryColor)

            Button('按钮2')
              .backgroundColor(this.theme.primaryColor)
              .opacity(0.7)
          }
        }
        .alignItems(HorizontalAlign.Start)
        .width('100%')
        .padding(15)
        .backgroundColor(this.theme.cardColor)
        .borderRadius(8)
      }
      .layoutWeight(1)
      .width('90%')
    }
    .width('100%')
    .height('100%')
    .backgroundColor(this.theme.backgroundColor)
    .animation({
      duration: 300,
      curve: Curve.EaseInOut
    })
  }
}
```

---

## 🔍 关键技术点

### 1. AppStorage 全局状态

```typescript
// 存储主题
AppStorage.setOrCreate('currentTheme', ThemeMode.Light)

// 读取主题
@StorageLink('currentTheme') themeMode: ThemeMode
```

### 2. @Watch 监听变化

```typescript
@StorageLink('currentTheme') @Watch('onThemeChange') themeMode: ThemeMode

onThemeChange() {
  // 主题变化时更新UI
  this.theme = this.themeManager.getCurrentTheme()
}
```

### 3. 平滑过渡

```typescript
.animation({
  duration: 300,
  curve: Curve.EaseInOut
})
```

---

## 📚 相关文章

- [第18篇 - 状态管理完全指南](../../docs/18-状态管理完全指南.md)
- [第21篇 - AppStorage与LocalStorage实战](../../docs/21-AppStorage与LocalStorage实战.md)
- [第22篇 - 状态管理最佳实践](../../docs/22-状态管理最佳实践.md)

---

## 💡 扩展功能

- ✨ 添加更多主题（蓝色、绿色、紫色等）
- ✨ 跟随系统主题
- ✨ 自定义主题编辑器
- ✨ 主题分享功能

---

**恭喜你完成全部10个示例项目！🎉**

继续学习更多鸿蒙开发知识，访问 [文档目录](../../docs/README.md)
