# 第32课：Computer Use 原理解析

**课时长度**：约55分钟

---

## 一、Computer Use 概述（10分钟）

### 1.1 什么是 Computer Use？

**Computer Use 让 AI 能够"看到"屏幕并控制鼠标和键盘。**

```
┌─────────────────────────────────────────────────────┐
│  Computer Use 工作流程                                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 屏幕截图 → AI 看到屏幕内容                    │
│                                                     │
│  2. AI 决策 → 选择要执行的动作                     │
│                                                     │
│  3. 执行动作 → 移动鼠标、点击、输入文字             │
│                                                     │
│  4. 重复直到任务完成                               │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 1.2 Computer Use vs 传统工具

```
┌─────────────────────────────────────────────────────┐
│  Computer Use vs 传统工具                              │
├─────────────────────────────────────────────────────┤
│                                                     │
│  传统工具：                                         │
│  • Read 读取文件内容                               │
│  • Edit 修改文件内容                               │
│  • Bash 执行命令                                   │
│                                                     │
│  Computer Use：                                      │
│  • 屏幕截图看到 GUI 应用                          │
│  • 点击按钮操作桌面应用                            │
│  • 识别图像中的内容                               │
│                                                     │
│  优势：能操作任何应用，不受限于命令行             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 二、屏幕截图与图像处理（15分钟）

### 2.1 截图实现原理

```typescript
// CCB 截图实现

class ScreenCapture {
  // 截图方法
  async captureScreen(): Promise<ImageBuffer> {
    // 1. 获取屏幕尺寸
    const { width, height } = await this.getScreenSize()

    // 2. 捕获屏幕内容
    const screenshot = await nativeCapture(width, height)

    // 3. 编码为 JPEG/PNG
    const encoded = await this.encodeImage(screenshot, 'png')

    // 4. 转换为 base64
    return this.toBase64(encoded)
  }

  // 多显示器支持
  async captureDisplay(displayIndex: number): Promise<ImageBuffer> {
    const displays = await this.getDisplays()
    const targetDisplay = displays[displayIndex]

    return nativeCapture(
      targetDisplay.width,
      targetDisplay.height,
      targetDisplay.x,
      targetDisplay.y
    )
  }

  // 区域截图
  async captureRegion(
    x: number,
    y: number,
    width: number,
    height: number
  ): Promise<ImageBuffer> {
    const fullScreen = await this.captureScreen()

    // 裁剪指定区域
    return this.cropImage(fullScreen, x, y, width, height)
  }
}
```

### 2.2 图像预处理

**【关键】图像需要预处理以优化 Token 使用。**

```typescript
// 图像预处理

class ImagePreprocessor {
  // 预处理流程
  async preprocess(image: ImageBuffer): Promise<ProcessedImage> {
    // 1. 调整大小（降低分辨率）
    const resized = await this.resize(image, {
      maxWidth: 1920,
      maxHeight: 1080,
      quality: 0.8,
    })

    // 2. 压缩（JPEG 压缩比 PNG 高）
    const compressed = await this.compress(resized, 'jpeg', 0.75)

    // 3. 转为 base64
    const base64 = this.toBase64(compressed)

    // 4. 计算 Token 消耗
    const tokenEstimate = this.estimateTokens(base64)

    return {
      data: base64,
      width: resized.width,
      height: resized.height,
      tokenEstimate,
    }
  }

  // 动态质量调整
  async adaptivePreprocess(
    image: ImageBuffer,
    budget: number
  ): Promise<ProcessedImage> {
    let quality = 0.9
    let maxDimension = 1920

    while (quality >= 0.5) {
      const processed = await this.preprocess(image, quality, maxDimension)

      if (processed.tokenEstimate <= budget) {
        return processed
      }

      // 降低质量或尺寸
      quality -= 0.1
      maxDimension -= 200
    }

    // 最终保底方案
    return this.preprocess(image, 0.5, 800)
  }
}
```

### 2.3 图像格式选择

```typescript
// 不同图像格式的对比

const IMAGE_FORMAT_COMPARISON = {
  PNG: {
    lossless: true,
    compression: 'low',
    tokenCost: 'high',
    useCase: '需要高清晰度',
  },
  JPEG: {
    lossless: false,
    compression: 'high',
    tokenCost: 'medium',
    useCase: '一般截图',
  },
  WebP: {
    lossless: true,
    compression: 'very high',
    tokenCost: 'low',
    useCase: '推荐使用',
  },
}

// CCB 使用策略
const FORMAT_STRATEGY = `
截图格式选择策略：

1. 界面截图（UI 元素清晰）
   → PNG 或 WebP，quality: 0.9

2. 文档截图（文字为主）
   → JPEG，quality: 0.8

3. 视频帧（动态内容）
   → JPEG，quality: 0.7

4. 缩略图预览
   → JPEG，quality: 0.5
`
```

---

## 三、键鼠控制的模拟（15分钟）

### 3.1 鼠标控制

```typescript
// CCB 鼠标控制

class MouseController {
  // 移动鼠标
  async moveTo(x: number, y: number): Promise<void> {
    await nativeMouse.move(x, y)
  }

  // 点击
  async click(
    x: number,
    y: number,
    button: 'left' | 'right' | 'middle' = 'left'
  ): Promise<void> {
    await this.moveTo(x, y)
    await nativeMouse.down(button)
    await this.sleep(50)  // 按下时长
    await nativeMouse.up(button)
  }

  // 双击
  async doubleClick(x: number, y: number): Promise<void> {
    await this.click(x, y)
    await this.sleep(100)
    await this.click(x, y)
  }

  // 拖拽
  async drag(
    startX: number,
    startY: number,
    endX: number,
    endY: number
  ): Promise<void> {
    await this.moveTo(startX, startY)
    await nativeMouse.down('left')

    // 缓慢移动
    const steps = 20
    for (let i = 1; i <= steps; i++) {
      const progress = i / steps
      const currentX = startX + (endX - startX) * progress
      const currentY = startY + (endY - startY) * progress
      await this.moveTo(currentX, currentY)
      await this.sleep(10)
    }

    await nativeMouse.up('left')
  }

  // 滚动
  async scroll(
    x: number,
    y: number,
    deltaX: number,
    deltaY: number
  ): Promise<void> {
    await this.moveTo(x, y)
    await nativeMouse.wheel(deltaX, deltaY)
  }
}
```

### 3.2 键盘控制

```typescript
// CCB 键盘控制

class KeyboardController {
  // 输入文字
  async type(text: string): Promise<void> {
    for (const char of text) {
      await nativeKeyboard.type(char)
      await this.sleep(50)  // 模拟打字速度
    }
  }

  // 按下按键
  async press(key: Key): Promise<void> {
    await nativeKeyboard.down(key)
    await nativeKeyboard.up(key)
  }

  // 组合键
  async hotkey(
    keys: Key[],
    action: () => Promise<void>
  ): Promise<void> {
    // 按下修饰键
    for (const key of keys) {
      await nativeKeyboard.down(key)
    }

    // 执行动作
    await action()

    // 释放修饰键
    for (const key of keys.reverse()) {
      await nativeKeyboard.up(key)
    }
  }

  // 常用快捷键
  async copy(): Promise<void> {
    await this.hotkey(['Ctrl'], () => this.press('C'))
  }

  async paste(): Promise<void> {
    await this.hotkey(['Ctrl'], () => this.press('V'))
  }

  async selectAll(): Promise<void> {
    await this.hotkey(['Ctrl'], () => this.press('A'))
  }

  async save(): Promise<void> {
    await this.hotkey(['Ctrl'], () => this.press('S'))
  }
}
```

### 3.3 动作坐标定位

**【关键】AI 需要能够定位屏幕上的元素。**

```typescript
// 坐标定位策略

class ElementLocator {
  // 1. 网格搜索
  async gridSearch(
    target: ImageBuffer,
    screen: ImageBuffer
  ): Promise<{ x: number; y: number } | null> {
    const gridSize = 10  // 将屏幕分成 10x10 网格
    const cellWidth = screen.width / gridSize
    const cellHeight = screen.height / gridSize

    // 在每个网格单元中搜索
    for (let row = 0; row < gridSize; row++) {
      for (let col = 0; col < gridSize; col++) {
        const cell = this.crop(
          screen,
          col * cellWidth,
          row * cellHeight,
          cellWidth,
          cellHeight
        )

        if (this.match(cell, target)) {
          return {
            x: Math.floor(col * cellWidth + cellWidth / 2),
            y: Math.floor(row * cellHeight + cellHeight / 2),
          }
        }
      }
    }

    return null
  }

  // 2. 特征点搜索
  async featureSearch(
    target: ImageBuffer,
    screen: ImageBuffer
  ): Promise<{ x: number; y: number } | null> {
    // 提取目标特征
    const targetFeatures = this.extractFeatures(target)

    // 在屏幕中滑动窗口搜索
    const windowSize = target.width

    for (let y = 0; y < screen.height - windowSize; y += 5) {
      for (let x = 0; x < screen.width - windowSize; x += 5) {
        const window = this.crop(screen, x, y, windowSize, windowSize)
        const windowFeatures = this.extractFeatures(window)

        // 特征匹配
        const similarity = this.compareFeatures(
          targetFeatures,
          windowFeatures
        )

        if (similarity > 0.9) {
          return { x, y }
        }
      }
    }

    return null
  }

  // 3. OCR 辅助定位
  async ocrLocate(
    text: string,
    screen: ImageBuffer
  ): Promise<{ x: number; y: number } | null> {
    // OCR 识别屏幕文字
    const ocrResults = await this.ocr(screen)

    // 匹配目标文字
    const target = ocrResults.find(
      r => r.text.toLowerCase().includes(text.toLowerCase())
    )

    if (target) {
      return {
        x: target.boundingBox.centerX,
        y: target.boundingBox.centerY,
      }
    }

    return null
  }
}
```

---

## 四、UI 元素识别策略（10分钟）

### 4.1 元素识别方法

```typescript
// UI 元素识别策略

class UIElementsRecognizer {
  // 1. OCR 文字识别
  async recognizeText(image: ImageBuffer): Promise<OCROutput> {
    return await tesseract.recognize(image, {
      lang: 'eng',
      psm: 6,  // 假设统一文本块
    })
  }

  // 2. 可视元素检测
  async detectElements(image: ImageBuffer): Promise<UIElement[]> {
    // 使用计算机视觉检测 UI 元素
    const detections = await visionModel.detect(image, {
      model: 'ui-element-detector-v1',
    })

    return detections.map(d => ({
      type: d.label,        // button, input, link, etc.
      boundingBox: d.bbox,
      text: d.text,
      confidence: d.confidence,
    }))
  }

  // 3. 颜色分割
  async segmentByColor(image: ImageBuffer): Promise<ColorRegion[]> {
    // 识别常见的 UI 颜色
    const uiColors = [
      { color: '#0078D4', name: 'primary' },      // Windows 蓝
      { color: '#1E88E5', name: 'primary' },       // Material 蓝
      { color: '#333333', name: 'text' },           // 深色文字
      { color: '#666666', name: 'secondary' },     // 次要文字
    ]

    return this.segmentByPalette(image, uiColors)
  }
}
```

### 4.2 元素层级识别

```typescript
// 元素层级识别

interface UIElement {
  id: string
  type: ElementType
  bounds: Rectangle
  children: UIElement[]
  attributes: Record<string, unknown>

  // 识别方法
  isClickable(): boolean
  isEditable(): boolean
  isVisible(): boolean
}

// 层级构建
class ElementHierarchyBuilder {
  buildHierarchy(
    elements: UIElement[],
    screenshot: ImageBuffer
  ): UIElement {
    // 1. 按位置排序
    const sorted = this.sortByPosition(elements)

    // 2. 识别容器
    const containers = this.identifyContainers(sorted)

    // 3. 构建层级
    const root = this.createRoot()

    for (const element of sorted) {
      const parent = this.findParent(element, containers)
      parent.children.push(element)
    }

    return root
  }
}
```

---

## 五、Computer Use 的安全考量（5分钟）

### 5.1 安全风险

```
┌─────────────────────────────────────────────────────┐
│  Computer Use 安全风险                                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  1. 误操作风险                                      │
│     • 点击了删除/确认按钮                           │
│     • 修改了错误的内容                               │
│     • 发送了敏感信息                               │
│                                                     │
│  2. 隐私泄露风险                                    │
│     • 屏幕内容被发送到 API                         │
│     • 密码框内容被捕获                            │
│                                                     │
│  3. 权限滥用风险                                    │
│     • 执行了未授权的操作                           │
│     • 访问了禁止的应用                             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 5.2 安全防护策略

```typescript
// 安全防护策略

class ComputerUseSecurity {
  // 1. 敏感内容过滤
  async filterSensitive(image: ImageBuffer): Promise<FilteredImage> {
    // 检测密码框
    const passwordFields = await this.detectPasswordFields(image)

    if (passwordFields.length > 0) {
      // 模糊处理密码框
      for (const field of passwordFields) {
        await this.blurArea(image, field.bounds)
      }
    }

    // 检测其他敏感内容
    const creditCards = await this.detectCreditCards(image)
    for (const card of creditCards) {
      await this.redactArea(image, card.bounds)
    }

    return image
  }

  // 2. 操作确认
  async confirmAction(action: ComputedAction): Promise<boolean> {
    // 高风险操作需要确认
    if (this.isHighRisk(action)) {
      return await this.showConfirmationDialog({
        title: 'Confirm Action',
        message: `即将执行: ${action.description}`,
        details: action.details,
      })
    }

    return true
  }

  // 3. 操作限制
  isHighRisk(action: ComputedAction): boolean {
    const highRiskPatterns = [
      /delete/i,
      /remove/i,
      /format/i,
      /drop.*table/i,
      /send.*email/i,
      /transfer.*money/i,
    ]

    return highRiskPatterns.some(p => p.test(action.description))
  }
}
```

---

## 六、本课小结

```
┌─────────────────────────────────────┐
│         第32课 关键概念               │
├─────────────────────────────────────┤
│ ✅ Computer Use 概述                 │
│ ✅ 屏幕截图与图像处理             │
│ ✅ 键鼠控制的模拟               │
│ ✅ UI 元素识别策略               │
│ ✅ Computer Use 安全考量         │
└─────────────────────────────────────┘

Computer Use 核心流程：
┌─────────────────────────────────────┐
│  截图 → 预处理 → 元素识别        │
│    ↓                              │
│  AI 决策 → 动作生成            │
│    ↓                              │
│  键鼠控制 → 结果验证            │
│    ↓                              │
│  循环直到任务完成                │
└─────────────────────────────────────┘
```

---

*第32课完成*
