# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

इंस्टाग्राम रील या यूट्यूब शॉर्ट्स जैसे मोबाइल-जैसे मीडिया रोल बनाने के लिए एक हल्का, उत्तरदायी रोल लाइब्रेरी।

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## विशेषताएं

- **Multiple Media Types**: छवियों, वीडियो और कस्टम HTML सामग्री के लिए समर्थन
- **Two प्रारंभ विधि**: HTML डेटा गुण या जावास्क्रिप्ट एपीआई
- **Touch & Keyboard Navigation**: स्वाइप इशारे और तीर कुंजी समर्थन
- **Seamless Infinite Scrolling**: लूपिंग (इंस्टाग्राम रील की तरह) के दौरान प्राकृतिक रैप-राउंड एनीमेशन
- **Smart Autoplay**: स्वचालित रूप से निरंतर प्लेबैक के लिए लूपिंग सक्षम करता है
- **Mouse Drag & Wheel Support**: माउस ड्रैग और व्हील स्क्रोलिंग के साथ पूर्ण डेस्कटॉप नेविगेशन
- **Customizable**: पहलू अनुपात, ऑटोप्ले, लूपिंग और अधिक के लिए लचीला विन्यास
- **Lightweight & Responsive**: मोबाइल और डेस्कटॉप दोनों उपकरणों के लिए अनुकूलित
- **No Dependencies**: शुद्ध वैनिला जावास्क्रिप्ट, कोई बाहरी पुस्तकालय आवश्यक नहीं
- **Event System**: रोल व्यवहार पर पूर्ण नियंत्रण के लिए कस्टम घटनाएं
- **उपलब्धता**: लेबल स्लाइड, निष्क्रिय स्लाइड निष्क्रियता, कीबोर्ड नेविगेशन और कम गति समर्थन

<a id="quick-start"></a>
## शीघ्र प्रारंभ

<a id="installation"></a>
### स्थापना

npm से स्थापित करेंः

```bash
npm install senangwebs-roll
```

पैकेज में इसके कॉन्फ़िगरेशन, आइटम प्रकार और सार्वजनिक तरीकों के लिए टाइपस्क्रिप्ट घोषणाएं शामिल हैं।

कॉमनजेएस के लिए, मौजूदा कंस्ट्रक्टर निर्यात उपलब्ध हैः `const SWR = require('senangwebs-roll')`।

या अपने HTML में सीधे संकलित CSS और JS फ़ाइलों को शामिल करेंः

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

टाइपस्क्रिप्ट या बंडल जावास्क्रिप्ट परियोजना के लिएः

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
### विधि 1: जावास्क्रिप्ट एपीआई (अनुशंसित)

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
### विधि 2: HTML डेटा गुण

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
## विन्यास विकल्प

| विकल्प | प्रकार | डिफ़ॉल्ट | विवरण |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | रोल का पहलू अनुपात (जैसे, '9:16', '16:9', '1:1') |
| `loop` | boolean | `false` | वस्तुओं के माध्यम से अनंत लूपिंग सक्षम करें (स्वचालित सक्षम जब `autoplay` सच है) |
| `autoplay` | boolean | `false` | लोड पर स्वचालित रूप से ऑटोप्ले शुरू करें (स्वचालित रूप से सक्षम करता है `loop` यदि स्पष्ट रूप से निर्धारित नहीं है) |
| `autoplayInterval` | number | `5000` | ऑटोप्ले स्लाइड के बीच का समय (मिलिसेंड) |
| `enableKeyboard` | boolean | `true` | तीर कुंजी नेविगेशन सक्षम करें |
| `enableTouch` | boolean | `true` | स्वाइप इशारा नेविगेशन सक्षम करें |
| `enableWheel` | boolean | `true` | माउस व्हील नेविगेशन सक्षम करें |
| `enableMouseDrag` | boolean | `true` | माउस ड्रैग नेविगेशन सक्षम करें |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | उपयोगकर्ता बातचीत पर ऑटोप्ले रोकें |
| `autoplayResumeDelay` | number | `3000` | ऑटोप्ले को फिर से शुरू करने में देरी (मिलिसेंड) |
| `transitionDuration` | number | `350` | स्लाइड्स के लिए एनीमेशन की अवधि (मिलीसेकंड) |
| `swipeThreshold` | number | `50` | नेविगेशन को ट्रिगर करने के लिए न्यूनतम स्वाइप दूरी (पिक्सेल) |

<a id="data-attribute-configuration"></a>
### डेटा एट्रिब्यूट कॉन्फ़िगरेशन

कॉन्फ़िगरेशन के लिए HTML डेटा गुणों का उपयोग करेंः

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
## एपीआई संदर्भ

<a id="methods"></a>
### विधि

<a id="navigation"></a>
#### नेविगेशन

- **`next()`** - अगले आइटम के लिए नेविगेट
- **`prev()`** - पिछले आइटम पर नेविगेट करें
- **`goTo(index)`** - विशिष्ट आइटम सूचकांक पर कूदें

<a id="item-management"></a>
#### आइटम प्रबंधन

- **`addItem(item, index)`** - रोल में नया आइटम जोड़ें (वैकल्पिक रूप से विशिष्ट सूचकांक पर)
- **`removeItem(index)`** - सूचकांक पर आइटम निकालें
- **`getCurrentIndex()`** - वर्तमान सक्रिय वस्तु सूचकांक प्राप्त करें
- **`getTotalItems()`** - वस्तुओं की कुल संख्या प्राप्त करें

<a id="playback-control"></a>
#### प्लेबैक नियंत्रण

- **`play()`** - ऑटोप्ले शुरू करें
- **`pause()`** - ऑटोप्ले को रोकें
- **`isPlaying()`** - जांचें कि क्या ऑटोप्ले सक्रिय है

<a id="event-system"></a>
#### घटना प्रणाली

- **`on(event, callback)`** - घटना के लिए सदस्यता लें
- **`off(event, callback)`** - घटना से सदस्यता रद्द करें
- **`getConfig()`** - वर्तमान विन्यास प्राप्त करें

<a id="lifecycle"></a>
#### जीवन चक्र

- **`destroy()`** - लंबित काम को रद्द करें, प्रबंधित वीडियो को रोकें, हैंडलर हटाएं, और मूल DOM नोड्स और स्वामित्व वाले गुणों को बहाल करें
- **`SWR.getInstance(selector)`** - एक मौजूदा उदाहरण प्राप्त करें या `null`
- **`SWR.initAll(root?)`** - प्रारंभ करें `[data-swr]` दस्तावेज या उपवृक्ष में तत्व और उनके उदाहरण लौटाएं

<a id="events"></a>
### घटनाएँ

- **`initialized`** - आरंभिकरण के बाद एक माइक्रो टास्क में जारी किया गया; निर्माण के तुरंत बाद सदस्यता लें
- **`navigationChanged`** - सक्रिय वस्तु में परिवर्तन होने पर जारी किया गया
- **`slideStarted`** - स्लाइड एनीमेशन शुरू होने पर उत्सर्जित
- **`slideCompleted`** - स्लाइड एनिमेशन पूरा होने पर उत्सर्जित
- **`autoplayStart`** - ऑटोप्ले शुरू होने पर उत्सर्जित
- **`autoplayPause`** - ऑटोप्ले प्यूज पर उत्सर्जित
- **`autoplayTick`** - प्रत्येक ऑटोप्ले अंतराल टिक पर उत्सर्जित
- **`autoplayPausedTemporarily`** - ऑटोप्ले अस्थायी रूप से रुकने पर उत्सर्जित
- **`swipeDetected`** - स्वाइप का पता लगाने पर उत्सर्जित
- **`tapDetected`** - जब टैप का पता लगाया जाता है तो उत्सर्जित होता है (टॉगल्स ऑटोप्ले)
- **`keyboardEvent`** - कीबोर्ड बातचीत पर उत्सर्जित
- **`wheelDetected`** - चूहे के पहिया का उपयोग करते समय उत्सर्जित
- **`dragDetected`** - जब माउस ड्रैग का पता लगाया जाता है तो उत्सर्जित होता है
- **`beforeRender`** - वस्तु के रेंडर से पहले जारी किया गया
- **`afterRender`** - वस्तुओं के रेंडर के बाद जारी किया गया
- **`itemAdded`** - जोड़ा जाने पर जारी किया गया
- **`itemRemoved`** - वस्तु को हटाने पर जारी किया गया
- **`itemUpdated`** - अंक को अद्यतन करते समय जारी किया गया
- **`itemsCleared`** - सभी वस्तुओं की मंजूरी के बाद जारी किया जाता है
- **`mediaPlaybackError`** - साथ जारी किया गया `{ index, error }` जब सक्रिय वीडियो ऑटोप्ले को अस्वीकार कर दिया जाता है
- **`destroy`** - सफाई के बाद एक बार जारी किया गया, सदस्यता की मंजूरी से पहले

<a id="item-object-structure"></a>
### आइटम वस्तु संरचना

<a id="video-item"></a>
#### वीडियो आइटम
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
#### छवि वस्तु
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### HTML आइटम
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## आरंभिकरण और जीवन चक्र

इन UMD/CDN निर्माण प्रारंभ करता है `[data-swr]` DOM पर मार्कअप तैयार है। स्वदेशी ईएसएम आयात में कोई स्वचालित डीओएम आरंभिकरण या वैश्विक असाइनमेंट नहीं है; `new SWR(...)` या `SWR.initAll(document)` स्पष्ट रूप से। सर्वर रेंडरिंग के दौरान आयात सुरक्षित हैं, लेकिन एक उदाहरण का निर्माण करने के लिए ब्राउज़र DOM की आवश्यकता होती है।

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

कॉन्फ़िगरेशन प्राथमिकता डिफ़ॉल्ट → जावास्क्रिप्ट विकल्प → डेटा गुण है। मौजूदा DOM स्लाइड कॉन्फ़िगर किए गए `items` पर प्राथमिकता रखते हैं। डुप्लिकेट निर्माण मौजूदा उदाहरण को लौटाता है और नए विकल्प लागू नहीं करता है। इसे पुनः कॉन्फ़िगर करने से पहले उदाहरण को नष्ट करें। नव सम्मिलित मार्कअप को एक और स्पष्ट `SWR.initAll(subtree)` कॉल द्वारा आरंभ किया जाता है।

राज्य परिवर्तन से पहले सक्रिय संक्रमण के दौरान नेविगेशन को अनदेखा किया जाता है। आइटम insertion/removal संक्रमण को व्यवस्थित करता है, वास्तविक DOM नोड्स को अपडेट करता है, और सक्रिय आइटम को जब संभव हो तब संरक्षित करता है। सक्रिय वस्तु को हटाने से अगली वस्तु या अंत में पिछली वस्तु का चयन होता है। अमान्य navigation/removal सूचकांक कुछ भी नहीं करते हैं; अमान्य सम्मिलन स्थान जोड़ें। खाली और एकल-स्लाइड रोल स्लाइड ऑटोप्ले नहीं चलाते हैं।

<a id="video-playback-and-trusted-html"></a>
## वीडियो प्लेबैक और विश्वसनीय HTML

स्लाइड ऑटोप्ले (`play()`/`pause()`) प्रत्येक वीडियो आइटम से अलग है `autoplay` विकल्प। SWR एक वीडियो को स्वचालित रूप से तभी चलाता है जब उसकी स्लाइड सक्रिय हो और वह वीडियो ऑटोप्ले का अनुरोध करता है। यह छिपे हुए वीडियो को रोकता है और दस्तावेज़ या रोल छिपे होने पर स्वचालित प्लेबैक को निलंबित करता है। एक अस्वीकृत `video.play()` उत्सर्जन `mediaPlaybackError`यह कभी भी एक अप्रचलित वादा अस्वीकार नहीं होता है। मोबाइल ऑटोप्ले के लिए म्यूट इनलाइन वीडियो का उपयोग करें, और जब प्लेबैक के लिए उपयोगकर्ता बातचीत की आवश्यकता हो तो मूल नियंत्रण उपलब्ध रखें।

कस्टम HTML `content` विश्वसनीय मार्कअप के रूप में डाला गया है। **SWR HTML को साफ नहीं करता है।** उपयोगकर्ता द्वारा उत्पन्न या बाहरी सामग्री को स्थानांतरित करने से पहले साफ करें SWR. DOM स्लाइड अपने मूल नोड्स और एप्लिकेशन श्रोताओं को बनाए रखते हैं।

लिंक, फ़ॉर्म, संपादन योग्य सामग्री, मूल मीडिया नियंत्रणों पर इशारा शुरू होता है, या `[data-swr-ignore]` उन नियंत्रणों के लिए आरक्षित हैं। एक वीडियो आइटम के `controls: false` सेट करें जब उसके पूरे वीडियो सतह रोल इशारा स्वीकार करना चाहिए। पिनज़ूम की अनुमति है। स्पर्श-उत्पन्न क्लिक डिडप्लिकेट होते हैं। कीबोर्ड शॉर्टकट फोकस्ड रोल को लक्षित करते हैं, एक अन्य रोल के बाहर घूमने के साथ; editable/control लक्ष्य अपनी चाबियाँ बनाए रखते हैं।

<a id="seamless-infinite-scrolling"></a>
## निर्बाध अंतहीन स्क्रोलिंग

SWR में बुद्धिमान रैप-राउंड एनीमेशन है जो इंस्टाग्राम रील के समान एक प्राकृतिक, निरंतर स्क्रॉलिंग अनुभव बनाता हैः

- **प्राकृतिक दिशा**: अंतिम आइटम को ऊपर ले जाने पर यह पहले आइटम तक ऊपर की ओर सुचारू रूप से आगे बढ़ता है (जार-जार नीचे कूदने के बिना)
- **Intuitive Flow**: पहले आइटम पर नीचे की ओर स्वाइप करते समय, यह अंतिम आइटम तक नीचे की ओर सुचारू रूप से जारी रहता है
- **स्वचालित लूप**जबः `autoplay: true` सेट है, `loop` निरंतर प्लेबैक के लिए स्वचालित रूप से सक्षम है
- **Seamless Transitions**: चिकनी, जीपीयू-गहन एनिमेशन के लिए अनुकूलित सीएसएस परिवर्तनों का उपयोग करता है

<a id="how-it-works"></a>
### यह कैसे काम करता है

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
## उदाहरण

<a id="example-1-basic-setup-with-autoplay"></a>
### उदाहरण 1: ऑटोप्ले के साथ मूल सेटअप

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### उदाहरण 2: मैनुअल लूप कंट्रोल

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### उदाहरण 3: घटनाओं का प्रबंधन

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
### उदाहरण 4: गतिशील सामग्री प्रबंधन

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
### उदाहरण 5: फुल फीचर सेटअप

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
### उदाहरण 6: कस्टम स्टाइल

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
## नेविगेशन कंट्रोल

<a id="keyboard"></a>
### कीबोर्ड
- **नीचे तीर** / **दाएँ तीर** - अगली वस्तु
- **तीर ऊपर** / **बाएं तीर** - पिछला आइटम
- **Space** - टॉगल ऑटोप्ले

### Touch/Mouse
- **ऊपर की ओर झुकना** / **ऊपर खींचें** - अगली वस्तु
- **नीचे स्वाइप करें** / **नीचे खींचें** - पिछला आइटम
- **Tap/Click** - टॉगल ऑटोप्ले
- ** माउस व्हील Up** - पिछला आइटम
- **Mouse Wheel Down** - अगला लेख

<a id="responsive-behavior"></a>
## प्रतिक्रियाशील व्यवहार

रोल अपने कंटेनर की चौड़ाई तक स्केल करता है और एक निश्चित रखता है **9:16** मोबाइल और डेस्कटॉप दोनों पर डिफ़ॉल्ट रूप से पहलू अनुपात। विन्यास `aspectRatio` (उदाहरण के लिए `16:9` या `1:1`) एक और निश्चित अनुपात चुनें। स्वचालित ब्रेकपॉइंट आधारित अनुपात स्विचिंग v1 का हिस्सा नहीं है।

<a id="important-behaviors"></a>
## महत्वपूर्ण व्यवहार

<a id="autoplay-and-loop"></a>
### ऑटोप्ले और लूप
- जब `autoplay: true` सेट है, `loop` स्वचालित रूप से सक्षम है (जब तक कि स्पष्ट रूप से सेट नहीं किया गया है `false`)
- यह अंतिम आइटम पर रुकने के बिना निरंतर प्लेबैक सुनिश्चित करता है
- ऑटो-लूपिंग अक्षम करने के लिए, स्पष्ट रूप से अपने विन्यास में `loop: false` सेट

<a id="seamless-wrap-animation"></a>
### सीमलेस रैप एनिमेशन
- जब `loop: true`, अंतिम आइटम से पहले आइटम तक नेविगेट (या इसके विपरीत) एक निर्बाध एनीमेशन का उपयोग करता है
- एक सहज अनुभव के लिए एनीमेशन दिशा उपयोगकर्ता के इशारा से मेल खाती है
- अंतिम आइटम पर ऊपर स्वाइप करें → पहले आइटम तक ऊपर बढ़ता है
- पहले आइटम पर नीचे स्वाइप करें → आखिरी आइटम तक नीचे की ओर जारी रखें

<a id="interaction-pausing"></a>
### अन्तरक्रिया विराम
- जब `enableAutoplayPauseOnInteraction: true`, उपयोगकर्ता इंटरैक्शन (स्वाइप, टैप, कीबोर्ड, व्हील, ड्रैग) अस्थायी रूप से ऑटोप्ले को रोकते हैं
- ऑटोप्ले `autoplayResumeDelay` मिलीसेकंड के बाद फिर से शुरू होता है
- Tap/click गैर इंटरैक्टिव रोल सतह टॉगल पर ऑटोप्ले on/off
- स्पष्ट `pause()` अस्थायी पुनः आरंभ को रद्द करता है; गैर-लूपिंग ऑटोप्ले अंतिम स्लाइड पर बंद हो जाता है
- दृश्यता निलंबन केवल प्लेबैक को फिर से शुरू करता है जो निलंबन से पहले अनुरोध किया गया था

<a id="accessibility"></a>
## उपलब्धता

- कीबोर्ड नेविगेशन सपोर्ट (शेल कुंजी)
- क्षेत्र और स्लाइड लेबल; प्रत्येक रोल पर `aria-label` या `aria-labelledby` प्रदान करें
- निष्क्रिय स्लाइड `inert` और `aria-hidden` का उपयोग करते हैं; जब इसका सक्रिय नियंत्रण गायब हो जाता है तो फोकस रोल पर स्थानांतरित होता है
- एक विनम्र लाइव क्षेत्र के माध्यम से मैनुअल नेविगेशन की घोषणा की
- मूल लिंक, फ़ॉर्म, संपादन योग्य सामग्री और वीडियो नियंत्रण इनपुट हैंडलिंग को बनाए रखते हैं
- `prefers-reduced-motion` के तहत उच्च विपरीत शैलियों और तत्काल संक्रमण

<a id="browser-support"></a>
## ब्राउज़र समर्थन

- Chrome/Edge (अंतिम)
- फ़ायरफ़ॉक्स (अंतिम)
- सफारी (अंतिम)
- मोबाइल ब्राउज़र (iOS सफारी, क्रोम मोबाइल)

<a id="license"></a>
## लाइसेंस

एमआईटी लाइसेंस

<a id="contributing"></a>
## योगदान

योगदान का स्वागत है! कृपया प्रश्न प्रस्तुत करने और अनुरोधों को वापस लेने के लिए स्वतंत्र महसूस करें।
