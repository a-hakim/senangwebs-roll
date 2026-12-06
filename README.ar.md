# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

مكتبة رول خفيفة الوزن والاستجابة لإنشاء رولات إعلامية شبيهة بالجهاز المحمول مماثلة لـ Instagram Reels أو YouTube Shorts.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

(![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png))

<a id="features"></a>
## الخصائص

- **متعدد أنواع الوسائط**: دعم الصور والفيديوهات والمحتوى HTML المخصص
- **Two طرق البدء**: صفات بيانات HTML أو API JavaScript
- **Touch & Keyboard Navigation**: إشارات التنقل ودعم مفتاح السهم
- **Seamless Infinite Scrolling**: حركة طبيعية حولها عند اللحظة (مثل Instagram Reels)
- **Smart Autoplay**: يُمكّن تلقائيًا من التشغيل في حلقة للاستماع المستمر
- **دعم الجذع والعجلة **: التنقل الكامل للمكتب مع سحب الجذع وتحريك العجلة
- **Customizable**: تكوين مرن لنسب الجانب ، واللعب الآلي ، والحلقة ، وغيرها
- **Lightweight & Responsive**: محسن لكل من أجهزة الهاتف المحمول والمنصة
- **no Dependencies**: JavaScript الفانيليا النقية، لا توجد مكتبات خارجية مطلوبة
- **Event System**: الأحداث المخصصة للسيطرة الكاملة على سلوك الرول
- **Accessibility**: شرائح مدونة، سذاجة غير نشطة، تشغيل لوحة المفاتيح، وتقليل دعم الحركة

<a id="quick-start"></a>
## بداية سريعة

<a id="installation"></a>
### التثبيت

التثبيت من npm:

```bash
npm install senangwebs-roll
```

وتشمل الحزمة إعلانات TypeScript لتكوينها وأنواع العناصر والطرق العامة.

بالنسبة لشركة CommonJS، لا يزال الصادرات الحالية للمصنعين متاحة: `const SWR = require('senangwebs-roll')`.

أو تضيف ملفات CSS و JS التي تم تجميعها مباشرة في HTML:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

لـ TypeScript أو مشروع JavaScript المجمّع:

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
### طريقة 1: API JavaScript (موصى بها)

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
### طريقة 2: صفات بيانات HTML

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
## خيارات الإعداد

| الخيار | النوع | الافتراضي | وصف |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | نسبة الجوانب للصورة (مثل "9:16" و"16:9" و"1:1") |
| `loop` | boolean | `false` | تمكين الحلقة المتناهي من خلال العناصر (تمكن تلقائيًا عندما `autoplay` صحيح) |
| `autoplay` | boolean | `false` | أبدأ التشغيل التلقائي تلقائياً عند الحمل `loop` إذا لم يتم تحديدها صراحة) |
| `autoplayInterval` | number | `5000` | الوقت بين الشرائح التلقائية (ميلي ثانية) |
| `enableKeyboard` | boolean | `true` | تمكين توجيه مفتاح السهم |
| `enableTouch` | boolean | `true` | تمكين التنقل عبر الإيماءات المتحركة |
| `enableWheel` | boolean | `true` | تمكين تشغيل عجلة الماوس |
| `enableMouseDrag` | boolean | `true` | تمكين التنقل السحب الفأر |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | توقف التشغيل الآلي على تفاعل المستخدم |
| `autoplayResumeDelay` | number | `3000` | تأخير قبل استئناف التشغيل الآلي (ميلي ثانية) |
| `transitionDuration` | number | `350` | مدة الرسوم المتحركة للوحة (ميلي ثانية) |
| `swipeThreshold` | number | `50` | الحد الأدنى من مسافة التنحيل لتنفيذ الملاحة (بيكسلات) |

<a id="data-attribute-configuration"></a>
### تكوين صفة البيانات

استخدم صفات بيانات HTML للتكوين:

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
## إشارة API

<a id="methods"></a>
### الأساليب

<a id="navigation"></a>
#### الملاحة

- **`next()`** - اتجه إلى المادة التالية
- **`prev()`** - التنقل إلى البند السابق
- **`goTo(index)`** - القفز إلى مؤشر البنود المحددة

<a id="item-management"></a>
#### إدارة البنود

- **`addItem(item, index)`** - إضافة عنصر جديد إلى الملف (بإختيار في مؤشر محدد)
- **`removeItem(index)`** - إزالة البند في المؤشر
- **`getCurrentIndex()`** - احصل على مؤشر البنود النشطة الحالية
- **`getTotalItems()`** - احصل على إجمالي عدد المواد

<a id="playback-control"></a>
#### التحكم في التشغيل

- **`play()`** - أبدأ التشغيل الآلي
- **`pause()`** - توقف التشغيل الآلي
- **`isPlaying()`** - تفقد إن كان التشغيل الآلي نشط

<a id="event-system"></a>
#### نظام الأحداث

- **`on(event, callback)`** - الاشتراك في الحدث
- **`off(event, callback)`** - إلغاء الاشتراك في الحدث
- **`getConfig()`** - تحصل على تشكيل الحالي

<a id="lifecycle"></a>
#### دورة الحياة

- **`destroy()`** - إلغاء العمل المنتظر، وقفه فيديوهات الإدارة، إزالة المعاملات، واستعادة العقد DOM الأصلية وصفات مملوكة
- **`SWR.getInstance(selector)`** - الحصول على مثال موجود أو `null`
- **`SWR.initAll(root?)`** - قم بتشغيل عناصر `[data-swr]` في مستند أو شجرة فرعية وإعادة حالاتها

<a id="events"></a>
### الأحداث

- **`initialized`** - تم إصدارها في مهمة صغيرة بعد البدء؛ الاشتراك مباشرة بعد البناء
- **`navigationChanged`** - يتم إصدارها عند تغيير المادة النشطة
- **`slideStarted`** - إصدار عند بدء الرسوم المتحركة
- **`slideCompleted`** - يتم إصدارها عند استكمال الرسوم المتحركة
- **`autoplayStart`** - إصدار عند بدء التشغيل الآلي
- **`autoplayPause`** - يتم إصداره عند توقف التشغيل التلقائي
- **`autoplayTick`** - تم إصدارها على كل علامة في فترة التشغيل الآلي
- **`autoplayPausedTemporarily`** - يتم إصدارها عندما يتوقف التشغيل التلقائي مؤقتاً
- **`swipeDetected`** - يتم إصدارها عند اكتشاف السحب
- **`tapDetected`** - يتم إصدارها عند اكتشاف النقرة (تضغط تلقائيًا)
- **`keyboardEvent`** - إصدار على التفاعل على لوحة المفاتيح
- **`wheelDetected`** - يتم إصدارها عند استخدام عجلة الماوس
- **`dragDetected`** - يتم إصدارها عند اكتشاف سحب الفأر
- **`beforeRender`** - تم إصدارها قبل أن يتم تسليم البند
- **`afterRender`** - تم إصدارها بعد تقديم البنود
- **`itemAdded`** - يتم إصدارها عند إضافة البند
- **`itemRemoved`** - يتم إصدارها عند إزالة البند
- **`itemUpdated`** - يتم إصدارها عند تحديث البند
- **`itemsCleared`** - تم إصدارها عندما يتم تصفية جميع البنود
- **`mediaPlaybackError`** - تم إصدارها `{ index, error }` عندما يتم رفض تشغيل الفيديو النشط
- **`destroy`** - تم إصدارها مرة واحدة بعد التنظيف ، قبل تصريح الاشتراكات

<a id="item-object-structure"></a>
### البند هيكل الموضوع

<a id="video-item"></a>
#### موضوع الفيديو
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
#### صورة المادة
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### عنصر HTML
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## البداية ودورة الحياة

(الـ) UMD/CDN البناء يبدأ `[data-swr]` علامة على DOM جاهزة. لا توجد إيرادات ESM الأصلية بداية DOM أو تعيينات عالمية تلقائية؛ `new SWR(...)` أو `SWR.initAll(document)` صراحة الإستيراد آمن أثناء تقديم الخادم، ولكن بناء مثال يتطلب DOM المتصفح.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

الأولوية الإعدادية هي الافتراضات → خيارات JavaScript → صفات البيانات. تتمتع النقطات DOM الموجودة بالأولوية على `items` الموضحة. تعيد البناء المكرر النسخة الحالية ولا تطبق خيارات جديدة. تدمير الحالة قبل إعادة تشكيلها. يتم تشغيل علامة إدخال جديدة بواسطة اتصال `SWR.initAll(subtree)` صريح آخر.

يتم تجاهل الملاحة أثناء الانتقال النشط قبل تغيير الحالة. البند insertion/removal يسوية الانتقال، وتحديث العقد DOM الفعلية، ويحافظ على البند النشط عندما يكون ذلك ممكنا. إزالة البند النشط يختار البند التالي، أو البند السابق في النهاية. مؤشرات navigation/removal غير صالحة لا تفعل شيئاً؛ وضعيات إدخال غير صالحة تُضاف. لا يتم تشغيل الرولات الفارغة والرولات ذات السلائد الواحدة للاستعراض التلقائي للسلائد.

<a id="video-playback-and-trusted-html"></a>
## إعادة تشغيل الفيديو و HTML موثوق به

التشغيل السريع (`play()`/`pause()`) منفصل عن كل عنصر فيديو `autoplay` خيار SWR يعزف الفيديو تلقائيًا فقط عندما يكون النقطة نشطة وأن الفيديو يطلب التشغيل التلقائي. إنه يوقف مقاطع الفيديو الخفية ويقفز التشغيل الآلي عندما يتم إخفاء الوثيقة أو الملف. رفض `video.play()` الإصدارات `mediaPlaybackError`لا تصبح أبداً رفضًا لوعد غير مسبوق. استخدم الفيديو الداخلي المُخفّف للاستعراض التلقائي للهواتف المحمولة، والحفاظ على التحكمات الأصلية متوفرة عندما يتطلب الاستعراض تفاعل المستخدم.

HTML المخصص `content` يتم إدخالها كعلامة موثوق بها **SWR لا تنظيف HTML.** تنظيف المحتوى الذي يولده المستخدم أو المحتوى الخارجي قبل نقله إلى SWR. يحتفظ شرائح DOM بعقداتها الأصلية ومستمع التطبيقات.

يبدأ الإيماءات على الروابط، والأنماط، والمحتوى الذي يمكن تحريره، والتحكم في وسائل الإعلام الأصلية، أو `[data-swr-ignore]` محفوظة لهذه التحكمات. قم بتعيين `controls: false` لقطة الفيديو عندما يجب أن تتقبل سطح الفيديو بأكمله إشارتات الرول. يُسمح بالزوم. النقرات المستمدة من التلمس يتم تكرارها. اختصارات لوحة المفاتيح تستهدف الرول المركز ، مع التدفق للخلف خارج الرول الآخر ؛ يحتفظ الأهداف editable/control بمفاتيحها.

<a id="seamless-infinite-scrolling"></a>
## التداول المنتظم

يحتوي SWR على الرسوم المتحركة الذكية التي تخلق تجربة تحريك طبيعية مستمرة مشابهة لـ Instagram Reels:

- **توجيه طبيعي**: عند السحب إلى الأعلى على العنصر الأخير، فإنه يستمر بسلاسة صعوداً إلى العنصر الأول (لا يقفز إلى أسفل)
- **Intuitive Flow**: عند السحب إلى أسفل على البند الأول، فإنه يستمر بسلاسة إلى أسفل إلى البند الأخير
- **حلقة تلقائية**متى: `autoplay: true` يتم تعيينها `loop` يتم تمكينها تلقائيًا للتشغيل المستمر
- **TransitionsSeamless**: يستخدم تحويلات CSS المحسنة لتحفيز الرسوم المتحركة السلسة المتسارعة مع GPU

<a id="how-it-works"></a>
### كيف يعمل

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
## أمثلة

<a id="example-1-basic-setup-with-autoplay"></a>
### مثال 1: الإعداد الأساسي مع التشغيل الآلي

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### مثال 2: التحكم اليدوي في الحلقة

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### مثال 3: التعامل مع الأحداث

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
### مثال 4: إدارة المحتوى الديناميكية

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
### مثال 5: إعداد كامل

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
### المثال 6: تصميم حسب الطلب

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
## التحكم في الملاحة

<a id="keyboard"></a>
### لوحة المفاتيح
- **السهم إلى أسفل** / **السهم على اليمين** - النقطة التالية
- **السهم إلى الأعلى** / **السهم اليسرى** - المادة السابقة
- **Space** - التشغيل التلقائي

<a id="touchmouse"></a>
### (Touch/Mouse)
- **إرفع** / **سحب إلى الأعلى** - النقطة التالية
- **انزلي إلى أسفل** / **سحب إلى أسفل** - المادة السابقة
- **Tap/Click** - إزالة التشغيل الآلي
- ** عجلة الماوس Up** - البند السابق
- ** الجرذ في أسفل ** - البند التالي

<a id="responsive-behavior"></a>
## سلوك مستجيب

تتناسب الملفات إلى عرض الحاوية وتحافظ على ثابتة **9:16** نسبة الجانب الافتراضية على كل من الهاتف المحمول والجهاز المكتبي الإعداد `aspectRatio` (على سبيل المثال، `16:9` أو `1:1`) لاختيار نسبة ثابتة أخرى. التبديل التلقائي للنسبة القائمة على نقطة الانقطاع ليس جزءًا من v1.

<a id="important-behaviors"></a>
## سلوكيات مهمة

<a id="autoplay-and-loop"></a>
### اللعب الذاتي والحلقة
- عندما `autoplay: true` يتم تعيينها `loop` يتم تمكينها تلقائيًا (ما لم يتم تعيينها صراحة على `false`)
- هذا يضمن التشغيل المستمر دون التوقف في البند الأخير
- لتعطيل الحلقة التلقائية ، حدد صراحة `loop: false` في تكوينك

<a id="seamless-wrap-animation"></a>
### الرسوم المتحركة
- عندما يستخدم `loop: true`، الملاحة من العنصر الأخير إلى الأول (أو العكس) حركة متحركة سلسة
- اتجاه الرسوم المتحركة يتطابق مع إشارة المستخدم لتجربة بديهية
- سرع إلى الأعلى على العنصر الأخير → يستمر إلى أعلى إلى العنصر الأول
- سرع إلى أسفل على البند الأول → يستمر إلى الأسفل إلى البند الأخير

<a id="interaction-pausing"></a>
### توقف التفاعل
- عند `enableAutoplayPauseOnInteraction: true` ، توقف تفاعلات المستخدم (التصفح ، النقر ، لوحة المفاتيح ، العجلة ، السحب) مؤقتاً للاستعراض التلقائي
- يتم استئناف التشغيل الآلي بعد ميل ثانية `autoplayResumeDelay`
- Tap/click على متبديلات سطح المزق غير التفاعلية للاعب الذاتي on/off
- إلغاء `pause()` المؤقتة استئناف غير الحلقة التشغيل التلقائي يتوقف في آخر شرائح
- يتم استئناف تعليق المرئية فقط التشغيل الذي تم طلبه قبل التعليق

<a id="accessibility"></a>
## الوصول

- دعم الملاحة على لوحة المفاتيح (مفاتيح السهم)
- علامات المنطقة والسلائد؛ إعطاء `aria-label` أو `aria-labelledby` على كل طاولة
- استخدام الزرقات غير النشطة `inert` و `aria-hidden` ؛ يتحرك التركيز إلى الرول عندما تختفي التحكم النشط فيه
- يتم الإعلان عن الملاحة اليدوية عبر منطقة حية مهذبة
- الروابط الأصلية، النماذج، المحتوى الذي يمكن تحريره، والتحكم في الفيديو تحتفظ بمعالجة المدخلات
- أساليب التباين العالي والانتقال الفوري تحت `prefers-reduced-motion`

<a id="browser-support"></a>
## دعم المتصفح

- Chrome/Edge (أحدث)
- فايرفوكس (أحدث)
- سفاري (الأخير)
- المتصفحات المحمولة (iOS Safari، Chrome Mobile)

<a id="license"></a>
## الترخيص

رخصة MIT

<a id="contributing"></a>
## المساهمة

المساهمات مرحب بها من فضلكم لا تترددوا في تقديم المسائل والسحب من طلباتكم
