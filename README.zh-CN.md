# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

一个轻量级,响应性强大的滚动库,用于创建类似于Instagram Reels或YouTube Shorts的移动式媒体滚动.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## 特性

- **多种媒体类型**:支持图像,视频和定制HTML内容
- **Two 启动方法**:HTML数据属性或JavaScript API
- **Touch & Keyboard Navigation**: 移动手势和箭头键支持
- **无无限滚动**:在循环时自然的绕绕动画 (如Instagram卷轴)
- **Smart自动播放**:自动启用循环连续播放
- ** 鼠标拖动和轮子支持**:全桌面导航,鼠标拖動和轮子滚动
- **Customizable**:灵活的配置,用于视角比率,自动播放,循环和更多
- **Lightweight & Responsive**:适用于移动和桌面设备
- **No 依赖性**:纯尼拉JavaScript,不需要外部图书馆
- **Event系统**:为完全控制滚动行为提供定制事件
- **可访问性**:标记滑幅,无动滑幅惰性,键盘导航和减少运动支持

<a id="quick-start"></a>
## 快速开始

<a id="installation"></a>
### 安装

从npm安装:

```bash
npm install senangwebs-roll
```

该包包含TypeScript的配置,项目类型和公共方法声明.

对于CommonJS而言,现有的制造商出口仍然可用:`const SWR = require('senangwebs-roll')`.

或直接将编译的CSS和JS文件添加到HTML中:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

对于TypeScript或捆绑的JavaScript项目:

```typescript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const roll = new SWR('#myRoll', {
    loop: true,
    items: [
        { type: 'image', src: 'image.jpg', alt: 'Demo image' }
    ]
});
```

<a id="method-1-javascript-api-recommended"></a>
### 方法1:JavaScript API (推)

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">

<div id="myRoll"></div>

<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
<script>
const roll = new SWR('#myRoll', {
    aspectRatio: '9:16',
    loop: true,
    autoplay: true,
    autoplayInterval: 5000,
    items: [
        {
            type: 'video',
            src: 'video.mp4',
            muted: true,
            playsinline: true
        },
        {
            type: 'image',
            src: 'image.jpg',
            alt: 'Demo Image'
        },
        {
            type: 'html',
            content: '<div style="height: 100%; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;"><h1>Custom Slide</h1></div>'
        }
    ]
});
</script>
```

<a id="method-2-html-data-attributes"></a>
### 方法2:HTML数据属性

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<!-- Automatically initializes on page load - no JavaScript required! -->
<div data-swr 
     data-swr-aspect-ratio="9:16" 
     data-swr-loop="true"
     data-swr-autoplay="true"
     data-swr-autoplay-interval="5000">
    <div data-swr-item>
        <video autoplay muted playsinline loop>
            <source src="video.mp4" type="video/mp4">
        </video>
    </div>
    <div data-swr-item>
        <img src="image.jpg" alt="Image">
    </div>
    <div data-swr-item>
        <div style="height: 100%; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;">
            <h1>Custom Content</h1>
        </div>
    </div>
</div>
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

<a id="configuration-options"></a>
## 配置选项

| 选择 | 类型 | 默认 | 描述 |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | 滚子的面积比率 (例如",9:16"",16:9"",1:1") |
| `loop` | boolean | `false` | 启用无限循环通过项目 (自动启用当 `autoplay` 是真的) |
| `autoplay` | boolean | `false` | 在负载时自动启动自动播放 `loop` 如果没有明确规定) |
| `autoplayInterval` | number | `5000` | 自动播放幻灯片之间的时间 (毫秒) |
| `enableKeyboard` | boolean | `true` | 启用箭头键导航 |
| `enableTouch` | boolean | `true` | 启用滑动手势导航 |
| `enableWheel` | boolean | `true` | 启用鼠标轮导航 |
| `enableMouseDrag` | boolean | `true` | 启用鼠标拖导航 |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | 在用户互动中暂停自动播放 |
| `autoplayResumeDelay` | number | `3000` | 在恢复自动播放之前的延迟 (毫秒) |
| `transitionDuration` | number | `350` | 幻灯片动画时间 (毫秒) |
| `swipeThreshold` | number | `50` | 引发导航的最小滑动距离 (像素) |

<a id="data-attribute-configuration"></a>
### 数据属性配置

使用HTML数据属性进行配置:

```html
<div data-swr
  data-swr-aspect-ratio="9:16"
  data-swr-loop="true"
  data-swr-autoplay="true"
  data-swr-autoplay-interval="4000"
  data-swr-autoplay-pause-on-interaction="true"
  data-swr-autoplay-resume-delay="3000"
  data-swr-keyboard="true"
  data-swr-touch="true"
  data-swr-transition="300"
  data-swr-swipe-threshold="40">
```

<a id="api-reference"></a>
## 标准指标

<a id="methods"></a>
### 方法

<a id="navigation"></a>
#### 航行

- **`next()`** - 导航到下一个项目
- **`prev()`** - 导航到前一条
- **`goTo(index)`** - 跳到特定项目指数

<a id="item-management"></a>
#### 项目管理

- **`addItem(item, index)`** - 加入新项目 (可在特定指数上选择)
- **`removeItem(index)`** - 删除指数
- **`getCurrentIndex()`** - 获取当前活动项目指数
- **`getTotalItems()`** - 获取所有物品的总数

<a id="playback-control"></a>
#### 播放控制

- **`play()`** - 自动播放
- **`pause()`** - 暂停自动播放
- **`isPlaying()`** - 检查自动播放是否活跃

<a id="event-system"></a>
#### 事件系统

- **`on(event, callback)`** - 订阅活动
- **`off(event, callback)`** - 取消活动的订阅
- **`getConfig()`** - 获取当前配置

<a id="lifecycle"></a>
#### 生命周期

- **`destroy()`** - 取消未完成的工作,暂停管理的视频,删除处理器,并恢复原始的DOM节点和所有属性
- **`SWR.getInstance(selector)`** - 获取现有实例或 `null`
- **`SWR.initAll(root?)`** - 在文档或子树中初始化`[data-swr]`元素,返回它们的实例

<a id="events"></a>
### 事件

- **`initialized`** - 启动后在微型任务中发行;立即建后订阅
- **`navigationChanged`** - 发出当活动项目变化时
- **`slideStarted`** - 当幻灯片动画启动时发射
- **`slideCompleted`** - 在幻灯片动画完成时发射
- **`autoplayStart`** - 在自动播放启动时发射
- 在自动播放暂停时发射的**`autoplayPause`**
- **`autoplayTick`** - 在每次自动播放间隔上发射
- **`autoplayPausedTemporarily`** - 当自动播放暂停时发射
- 发射时发射的**`swipeDetected`**
- **`tapDetected`** - 当检测到触摸时发射 (自动播放 toggles)
- **`keyboardEvent`** - 通过键盘交互发射
- **`wheelDetected`** - 在使用鼠标轮时发射
- **`dragDetected`** - 当发现鼠标拖动时发射
- **`beforeRender`** - 发放前的项目
- **`afterRender`** - 产品转换后发放
- 发放时发放的**`itemAdded`**
- 排放时发放的**`itemRemoved`**
- 发行时发放的**`itemUpdated`**
- **`itemsCleared`** - 所有项目清除后发放
- **`mediaPlaybackError`** - 当拒绝主动视频自动播放时,与 `{ index, error }`一起发射
- **`destroy`** - 清除后发行一次,在订阅清除之前

<a id="item-object-structure"></a>
### 项目对象结构

<a id="video-item"></a>
#### 视频项目
```javascript
{
    type: 'video',
    src: 'path/to/video.mp4',
    mimeType: 'video/mp4',
    autoplay: true,
    muted: true,
    playsinline: true,
    loop: false
}
```

<a id="image-item"></a>
#### 图像项目
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### HTML 项目
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## 启动和生命周期

在 UMD/CDN 构建初始化 `[data-swr]` 在DOM准备. 在本地ESM进口中,没有自动的DOM初始化或全球分配; `new SWR(...)` 或 `SWR.initAll(document)` 显而易见. 在服务器染期间,进口安全,但构建实例需要浏览器DOM.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

配置优先级是默认 → JavaScript选项 →数据属性. 现有DOM幻灯片优先于配置的`items`. 复制构造返回现有的实例,不应用新的选项. 在重新配置之前,摧毁实例. 新插入的标记由另一个明确的`SWR.initAll(subtree)`调用启动.

在状态变化之前,在活跃的过渡期间的导航被忽视. 项目insertion/removal解决了过渡,更新了实际的DOM节点,并在可能的情况下保存了活跃项. 删除活动项目选择下一个项目,或最后的前一个项目. 无效的navigation/removal索引没有任何作用;无效的插入位置附加. 单幻灯片的空并不能自动播放幻灯片.

<a id="video-playback-and-trusted-html"></a>
## 视频播放和可靠的HTML

自动播放幻灯片 (`play()`/`pause()`) 与每个视频项目分开. `autoplay` 没有任何选择. SWR 只有当其幻灯片激活并且该视频要求自动播放时,自动播出视频. 它暂停隐藏的视频,并在文件或卷被隐藏时停止自动播放. 拒绝 `video.play()` 排放量 `mediaPlaybackError`它永远不会成为一个未经处理的承诺. 使用沉默的直线视频进行移动自动播放,并且在播放可能需要用户互动时保持原生控制.

定制HTML `content` 作为可信的标记. **SWR 没有净化HTML.** 在将其传输到用户生成或外部内容之前, SWR. 它们保留原始节点和应用程序听器.

在链接,表格,可编辑内容,本土媒体控制器上启动手势,或者`[data-swr-ignore]`为这些控制器保留. 设置视频项的`controls: false`,当整个视频表面都应该接受滚动手势时. 缩是允许的. 通过触摸来导出的点击被减倍. 键盘快捷方式针对聚焦的滚子,在另一个滚子外悬而落后;editable/control目标保留其钥匙.

<a id="seamless-infinite-scrolling"></a>
## 无无限滚动

SWR具有智能的包装动画,创造了类似于Instagram Reels的自然,连续滚动体验:

- **自然方向**:在最后一项上时,它顺利向上延续到第一个项目 (不跳下)
- **Intuitive Flow**:在第一个项目上滑向下时,它顺利继续下去到最后一个项目
- **自动循环**当: `autoplay: true` 是设置的, `loop` 已自动启用连续播放
- **无转型**:使用优化的CSS转换来实现光滑的GPU加速动画

<a id="how-it-works"></a>
### 它是如何工作的

```javascript
// Autoplay automatically enables loop for seamless continuous playback
const roll = new SWR('#roll', {
    autoplay: true,  // loop is automatically set to true
    autoplayInterval: 3000
});

// Or manually enable loop for seamless infinite scrolling
const roll2 = new SWR('#roll2', {
    loop: true  // Enables seamless wrap-around navigation
});
```

<a id="examples"></a>
## 举例

<a id="example-1-basic-setup-with-autoplay"></a>
### 举例1:自动播放的基本设置

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### 举例2:手动循环控制

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### 举例3:事件处理

```javascript
const roll = new SWR('#roll');

// Listen to item changes
roll.on('navigationChanged', (data) => {
    console.log(`Now showing item ${data.newIndex + 1} of ${data.totalItems}`);
});

// Listen to slide completion
roll.on('slideCompleted', (data) => {
    console.log('Slide animation completed');
});

// Control autoplay
roll.on('autoplayStart', () => {
    console.log('Autoplay started');
});

// Listen to user interactions
roll.on('swipeDetected', (data) => {
    console.log('Swipe direction:', data.direction);
});

roll.on('tapDetected', () => {
    console.log('Tap detected - autoplay toggled');
});
```

<a id="example-4-dynamic-content-management"></a>
### 举例4:动态内容管理

```javascript
const roll = new SWR('#roll');

// Add items dynamically
roll.addItem({
    type: 'image',
    src: 'new-image.jpg',
    alt: 'New Image'
});

// Add at specific position
roll.addItem({
    type: 'video',
    src: 'video.mp4',
    muted: true
}, 1);

// Remove items
roll.removeItem(0);

// Navigate programmatically
roll.next();  // Go to next item
roll.prev();  // Go to previous item
roll.goTo(2); // Jump to specific item

// Check current state
console.log(`Total items: ${roll.getTotalItems()}`);
console.log(`Current index: ${roll.getCurrentIndex()}`);
console.log(`Is playing: ${roll.isPlaying()}`);
```

<a id="example-5-full-featured-setup"></a>
### 举例5:全功能设置

```javascript
const roll = new SWR('#roll', {
    aspectRatio: '9:16',
    autoplay: true,
    autoplayInterval: 4000,
    transitionDuration: 500,
    enableKeyboard: true,
    enableTouch: true,
    enableWheel: true,
    enableMouseDrag: true,
    enableAutoplayPauseOnInteraction: true,
    autoplayResumeDelay: 2000,
    swipeThreshold: 50,
    items: [
        { type: 'video', src: 'video1.mp4', muted: true },
        { type: 'image', src: 'image1.jpg', alt: 'Image' },
        { type: 'html', content: '<div class="custom-slide">Content</div>' }
    ]
});

// Listen to all events
roll.on('initialized', () => console.log('Ready!'));
roll.on('slideCompleted', (data) => console.log('Slide:', data.index));
roll.on('autoplayStart', () => console.log('Playing'));
roll.on('autoplayPause', () => console.log('Paused'));
```

<a id="example-6-custom-styling"></a>
### 举例6:定制造型

```css
/* Set aspectRatio through configuration or data-swr-aspect-ratio. */

/* Customize item styling */
.my-roll [data-swr-item] {
    border-radius: 8px;
}

/* Custom transition */
.my-roll .swr-container {
    transition-timing-function: cubic-bezier(0.25, 0.1, 0.25, 1) !important;
}
```

<a id="navigation-controls"></a>
## 导航控制

<a id="keyboard"></a>
### 键盘
- **箭头下** / **箭右边** - 下一个项目
- **箭头升起** / **左边的箭** - 上一个项目
- **空间** - 切换自动播放

### Touch/Mouse
- **升** / **拉起** - 下一个项目
- **往下滑** / **拉下** - 上一个项目
- **Tap/Click** - 切换自动播放
- ** 鼠标轮 Up** - 上一篇文章
- **滑鼠轮子下降** - 下一个项目

<a id="responsive-behavior"></a>
## 响应态度

滚筒尺度达到容器宽度,保持固定 **9:16** 在移动和桌面上默认的视角比率. 配置 `aspectRatio` (例如, `16:9` 或 `1:1`) 选择另一个固定比例. 基于断点的自动比率切换不是v1的一部分.

<a id="important-behaviors"></a>
## 重要行为

<a id="autoplay-and-loop"></a>
### 自动播放和循环
- 当 `autoplay: true` 是设置的, `loop` 已自动启用 (除非明确设置为 `false`)
- 这可以确保在最后一个项目中停止的连续播放
- 为了禁用自动循环,明确设置`loop: false`在您的配置中

<a id="seamless-wrap-animation"></a>
### 无包装动画
- 当`loop: true`从最后一项到第一个 (或相反) 导航时,使用无动画
- 动画方向与用户的手势相匹配,以实现直观体验
- 在最后一项上升 → 继续上升到第一项
- 在第一个项目上滑向下 →继续下去到最后一个项目

<a id="interaction-pausing"></a>
### 互动暂停
- 当`enableAutoplayPauseOnInteraction: true`时,用户互动 (滑动,触摸,键盘,轮子,拖动) 暂停自动播放
- 在`autoplayResumeDelay`毫秒后自动播放恢复
- 无互动滚动表面开关的Tap/click自动播放 on/off
- 显而易见的`pause()`取消了暂时恢复;在最后一张幻灯片上,无循环自动播放停止
- 可见性暂停只恢复在暂停之前请求的播放

<a id="accessibility"></a>
## 获取性

- 键盘导航支持 (箭头键)
- 区域和幻灯片标签;在每个卷上提供`aria-label`或`aria-labelledby`
- 无动幻灯片使用`inert`和`aria-hidden`;当其活性控制消失时,重点转向滚子
- 通过礼貌的现场区域进行手动导航
- 原创链接,表格,可编辑的内容和视频控制保持输入处理
- 在`prefers-reduced-motion`下,高对比风格和即时过渡

<a id="browser-support"></a>
## 浏览器支持

- Chrome/Edge (最新)
- 最后的Firefox
- 沙法里 (最新)
- 移动浏览器 (iOS Safari,Chrome Mobile)

<a id="license"></a>
## 许可证

麻省理工学院许可证

<a id="contributing"></a>
## 贡献

捐款是受欢迎的! 您可以随时提交问题和提取请求.
