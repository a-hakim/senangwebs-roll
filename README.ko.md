# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

인스타그램 릴이나 유튜브 쇼트와 유사한 모바일 같은 미디어 롤을 만드는 가볍고 반응형 롤 라이브러리

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## 특징

- **Multiple Media Types**: 이미지, 비디오 및 사용자 지정 HTML 콘텐츠 지원
- **Two 초기화 방법**: HTML 데이터 속성 또는 자바스크립트 API
- **Touch & Keyboard Navigation**: 스위프 동작 및 화살표 키 지원
- **Seamless Infinite Scrolling**: 루핑을 할 때 자연스러운 롤-아웃 애니메이션 (Instagram Reels와 같은)
- **Smart Autoplay**: 연속 재생을 위해 자동으로 루핑을 활성화합니다
- **Mouse Drag & Wheel Support**: 마우스 드래그 및 휠 스크롤을 통해 전체 데스크톱 내비게이션
- **Customizable**: 측면 비율, 자동 재생, 루핑 등에 대한 유연한 구성
- **Lightweight & Responsive**: 모바일 및 데스크톱 장치 모두에 최적화
- **Z No Dependencies**: 순수한 바닐라 자바스크립트, 외부 라이브러리가 필요하지 않습니다
- **Event System**: 롤 동작에 대한 완전한 통제를 위한 사용자 지정 이벤트
- ** 접근성**: 레이블된 슬라이드, 비활성 슬라이드 비효율성, 키보드 내비게이션 및 감소된 운동 지원

<a id="quick-start"></a>
## 빠른 시작

<a id="installation"></a>
### 설치

npm에서 설치:

```bash
npm install senangwebs-roll
```

패키지는 구성, 항목 유형 및 공개 방법의 타입스크립트 선언을 포함합니다.

코먼JS의 경우 기존의 건설업체 수출은 여전히 사용할 수 있습니다: `const SWR = require('senangwebs-roll')`

또는 컴파일된 CSS 및 JS 파일을 HTML에 직접 포함하십시오:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

타입스크립트 또는 결합된 자바스크립트 프로젝트:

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
### 방법 1: 자바스크립트 API ( 추천)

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
### 방법 2: HTML 데이터 속성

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
## 구성 옵션

| 옵션 | 종류 | 기본 설정 | 설명 |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | 롤의 측면 비율 (예를 들어, '9:16', '16:9', '1:1') |
| `loop` | boolean | `false` | 아이템을 통해 무한한 루핑을 활성화 (자동적으로 활성화되면 `autoplay` 사실입니다) |
| `autoplay` | boolean | `false` | 로드에서 자동 재생을 시작 (자동적으로 활성화) `loop` 명시적으로 설정되지 않은 경우) |
| `autoplayInterval` | number | `5000` | 자동 재생 슬라이드 사이의 시간 (밀리초) |
| `enableKeyboard` | boolean | `true` | 화살표 탐색을 활성화 |
| `enableTouch` | boolean | `true` | 스라이프 동작 탐색을 활성화 |
| `enableWheel` | boolean | `true` | 마우스 바퀴 탐색을 활성화 |
| `enableMouseDrag` | boolean | `true` | 마우스 드래그 네비게이션을 활성화 |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | 사용자 상호작용에서 자동 재생을 중지 |
| `autoplayResumeDelay` | number | `3000` | 자동 재생을 재개하기 전에 지연 (밀리초) |
| `transitionDuration` | number | `350` | 슬라이드의 애니메이션 기간 (밀리초) |
| `swipeThreshold` | number | `50` | 탐색을 촉발하기 위한 최소 스라이프 거리 (피클셀) |

<a id="data-attribute-configuration"></a>
### 데이터 속성 구성

구성에 HTML 데이터 속성을 사용:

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
## API 참조

<a id="methods"></a>
### 방법

<a id="navigation"></a>
#### 항해

- **`next()`** - 다음 항목으로 이동
- **`prev()`** - 이전 항목으로 이동
- **`goTo(index)`** - 특정 항목 인덱스에 점프

<a id="item-management"></a>
#### 항목 관리

- **`addItem(item, index)`** - 롤에 새로운 항목을 추가 (특정 지표에서 선택적으로)
- **`removeItem(index)`** - 지표에서 항목을 제거
- **`getCurrentIndex()`** - 현재 활성 항목 지수를 얻으십시오
- **`getTotalItems()`** - 전체 항목을 얻으십시오

<a id="playback-control"></a>
#### 재생 제어

- **`play()`** - 오토플레이 시작
- **`pause()`** - 자동 재생을 중지
- **`isPlaying()`** - 자동 재생이 활성화되었는지 확인하세요

<a id="event-system"></a>
#### 이벤트 시스템

- **`on(event, callback)`** - 이벤트에 가입하세요
- **`off(event, callback)`** - 이벤트에서 가입을 취소
- **`getConfig()`** - 현재 구성을 얻으십시오

<a id="lifecycle"></a>
#### 생명주기

- **`destroy()`** - 대기 중인 작업을 취소하고 관리되는 비디오를 일시 중지하고 핸들러를 제거하고 원래 DOM 노드와 소유 속성을 복원합니다
- **`SWR.getInstance(selector)`** - 기존 인스턴스 또는 `null`를 얻으십시오
- **`SWR.initAll(root?)`** - 문서 또는 하위 나무에서 `[data-swr]` 요소를 초기화하고 그 인스턴스를 반환

<a id="events"></a>
### 사건

- **`initialized`** - 초기화 후 마이크로태스크에서 발급; 제작 직후 가입
- **`navigationChanged`** - 활성 항목의 변경에 의해 발행
- **`slideStarted`** - 슬라이드 애니메이션이 시작될 때 방출
- **`slideCompleted`** - 슬라이드 애니메이션이 완료되면 방출
- **`autoplayStart`** - 자동 재생이 시작되면 발사됩니다
- **`autoplayPause`** - 자동 재생 중단 시 방출
- **`autoplayTick`** - 각 자동 재생 간격 틱에서 방출
- **`autoplayPausedTemporarily`** - 자동 재생이 일시적으로 중단되면 발송됩니다
- **`swipeDetected`** - 스라이프 감지될 때 방출
- **`tapDetected`** - 탭이 감지될 때 방출된다 (토그글 자동 재생)
- **`keyboardEvent`** - 키보드 상호작용에서 방출
- **`wheelDetected`** - 마우스 휠을 사용했을 때 방출
- **`dragDetected`** - 마우스 드래그가 감지되면 방출
- **`beforeRender`** - 항목이 발급되기 전에 발급
- **`afterRender`** - 항목 렌더링 후 발행
- **`itemAdded`** - 항목을 추가할 때 발급
- **`itemRemoved`** - 항목을 제거할 때 발행
- **`itemUpdated`** - 항목의 업데이트 시 발행
- **`itemsCleared`** - 모든 항목이 클리어되면 발행됩니다
- **`mediaPlaybackError`** - 활성 비디오 자동 재생을 거부할 때 `{ index, error }`와 함께 방출됩니다.
- **`destroy`** - 청결 후 한 번, 가입을 정제하기 전에 발행

<a id="item-object-structure"></a>
### 항목 객체 구조

<a id="video-item"></a>
#### 비디오 항목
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
#### 이미지 아이템
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### HTML 항목
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## 초기화 및 라이프 사이클

이 UMD/CDN 빌드 초기화 `[data-swr]` DOM에 표시가 준비됐습니다. 본국적 ESM 수입은 자동 DOM 초기화 또는 글로벌 할당이 없습니다. `new SWR(...)` 또는 `SWR.initAll(document)` 분명히 수입은 서버 렌더링 중에 안전하지만 인스턴스를 구축하려면 브라우저 DOM가 필요합니다.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

설정 우선 순위는 기본 설정 → 자바스크립트 옵션 → 데이터 속성입니다. 기존의 DOM 슬라이드는 구성된 `items`에 우선순위를 갖는다. 복제 구조는 기존의 인스턴스를 반환하고 새로운 옵션을 적용하지 않습니다. 재구성하기 전에 인스턴스를 파괴하십시오. 새로 삽입된 마크업은 또 다른 명시적인 `SWR.initAll(subtree)` 호출으로 시작됩니다.

활성 전환 기간 동안의 탐색은 상태 변화 전에 무시됩니다. 항목 insertion/removal는 전환을 조정하고 실제 DOM 노드를 업데이트하고 가능한 경우 활성 항목을 보존합니다. 활성 항목을 제거하면 다음 항목 또는 마지막에서 이전 항목을 선택합니다. 유효하지 않은 navigation/removal 지수는 아무것도 하지 않습니다. 유효하지 않은 삽입 위치가 추가됩니다. 빈 슬라이드 및 싱글 슬라이드 롤은 슬라이드 자동 재생을 실행하지 않습니다.

<a id="video-playback-and-trusted-html"></a>
## 비디오 재생 및 신뢰할 수 있는 HTML

슬라이드 자동 재생 (`play()`/`pause()`) 는 각 비디오 항목의 `autoplay` 선택의 여지가 있습니다. SWR 슬라이드가 활성화되어 있고 그 비디오가 자동 재생을 요청할 때만 자동으로 비디오를 재생합니다. 숨겨진 동영상을 중지하고 문서 또는 롤이 숨겨져 있을 때 자동 재생을 중단합니다. 거절된 `video.play()` 방출 `mediaPlaybackError`그것은 결코 처리되지 않은 약속의 거부가 되지 않습니다. 모바일 오토플레이를 위해 마우드 된 인라인 비디오를 사용하고 재생이 사용자 상호 작용을 필요로 할 때 네이티브 컨트롤을 사용할 수 있습니다.

사용자 지정 HTML `content` 신뢰할 수 있는 마크업으로 삽입됩니다. **SWR HTML를 해독하지 않습니다.** 사용자 생성 또는 외부 콘텐츠를 위생화하여 SWR. DOM 슬라이드는 원래 노드와 애플리케이션 청취자를 유지합니다.

제스처는 링크, 양식, 편집 가능한 콘텐츠, 네이티브 미디어 컨트롤 또는 `[data-swr-ignore]`에서 시작됩니다. 비디오 아이템의 `controls: false`를 설정하면 전체 비디오 표면이 롤 동작을 받아들여야 합니다. 줌은 허용됩니다. 터치에서 생성된 클릭은 배제됩니다. 키보드 단축키는 중점화된 롤을 대상으로 하며, 다른 롤 밖에서 헤엄쳐 넘어지는 것을 목표로 한다. editable/control 룰은 열쇠를 유지한다.

<a id="seamless-infinite-scrolling"></a>
## 원활한 무한 스롤링

SWR는 인스타그램 릴과 유사한 자연적이고 지속적인 스크롤 경험을 만드는 지능형 랩-라운드 애니메이션을 제공합니다.

- **자연적 방향**: 마지막 항목을  swiping, 그것은 원활하게 첫 번째 항목으로 위로 계속됩니다 (저로 도약하지 않습니다)
- **Intuitive Flow**: 첫 번째 항목을 아래로 swiping 할 때, 그것은 부드럽게 마지막 항목으로 아래로 계속됩니다
- **자동 루프**언제: `autoplay: true` 설정되어 있습니다. `loop` 자동으로 연속 재생을 가능하게 합니다.
- **Seamless Transitions**: 부드럽고 GPU 가속화된 애니메이션을 위해 최적화된 CSS 변환을 사용합니다

<a id="how-it-works"></a>
### 어떻게 작동 하는 것 입니까?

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
## 예제

<a id="example-1-basic-setup-with-autoplay"></a>
### 예제 1: 자동 재생으로 기본 설정

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### 예제 2: 수동 로프 제어

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### 예제 3: 사건 처리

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
### 예제 4: 역동적인 콘텐츠 관리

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
### 예제 5: 전체 기능 설정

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
### 예제 6: 사용자 정의 스타일링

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
## 항해 제어

<a id="keyboard"></a>
### 키보드
- **아쉬 다운** / **오른쪽 화살표** - 다음 항목
- **화살표** / **좌파 화살표** - 이전 항목
- **Space** - 자동 재생을 이동

### Touch/Mouse
- **위로  swipe** / **위로 끌어올라** - 다음 항목
- **아래로 스라이프** / **아래로 끌고** - 이전 항목
- **Tap/Click**
- **Mouse Wheel Up** - 이전 항목
- **Mouse Wheel Down** - 다음 항목

<a id="responsive-behavior"></a>
## 반응적 인 행동

롤은 컨테이너 너비로 확장되어 고정된 **9:16** 모바일과 데스크톱 모두에서 기본 측면 비율. 구성 `aspectRatio` (예를 들어, `16:9` 또는 `1:1`) 는 다른 고정 비율을 선택한다. 자동적인 분단점 기반 비율 전환은 v1의 일부가 아닙니다.

<a id="important-behaviors"></a>
## 중요 한 행동

<a id="autoplay-and-loop"></a>
### 자동 재생 및 루프
- 언제 `autoplay: true` 설정되어 있습니다. `loop` 자동으로 설정되어 있습니다. `false`)
- 이것은 마지막 항목에서 멈추지 않고 연속 재생을 보장합니다
- 자동 루핑을 비활성화하려면 `loop: false`를 설정합니다

<a id="seamless-wrap-animation"></a>
### 원활한 랩 애니메이션
- `loop: true`에서 마지막 항목에서 첫 번째 항목 (또는 반대로) 로 이동할 때 원활한 애니메이션을 사용합니다
- 애니메이션 방향은 직관적인 경험을 위해 사용자의 동작과 일치합니다
- 마지막 항목을  swipe up → 1 항목으로 계속 올라갑니다
- 첫 번째 항목을 아래로 swipe → 마지막 항목으로 계속 하향

<a id="interaction-pausing"></a>
### 상호 작용 중단
- `enableAutoplayPauseOnInteraction: true`에서 사용자 상호 작용 (스라이프, 탭, 키보드, 바퀴, 드래그) 은 일시적으로 자동 재생을 중단합니다.
- `autoplayResumeDelay` 밀리초 후에 자동 재생이 재개됩니다
- Tap/click 상호 작용하지 않는 롤 표면 스위치에서 자동 재생 on/off
- 명시적으로 `pause()`은 일시적인 재개 작업을 취소합니다.
- 가시성 중단은 중지 전에 요청된 재생만 재개합니다

<a id="accessibility"></a>
## 접근성

- 키보드 내비게이션 지원 (축키 키)
- 지역과 슬라이드 라벨; 각 롤에 `aria-label` 또는 `aria-labelledby`를 표시하십시오.
- 비활성 슬라이드는 `inert` 및 `aria-hidden`를 사용한다. 활성 제어기가 사라지면 중점은 롤로 이동합니다.
- 매뉴얼 네비게이션은 예민한 라이브 영역을 통해 발표됩니다.
- 네이티브 링크, 양식, 편집 가능한 콘텐츠 및 비디오 컨트롤은 입력 처리 기능을 유지합니다.
- `prefers-reduced-motion`에 따라 높은 콘스트라트 스타일과 즉각적인 전환

<a id="browser-support"></a>
## 브라우저 지원

- Chrome/Edge (최후)
- 파이어폭스 (최종)
- 사파리 (최후)
- 모바일 브라우저 (iOS 사파리, 크롬 모바일)

<a id="license"></a>
## 라이센스

MIT 라이선스

<a id="contributing"></a>
## 공헌

기증은 환영합니다! 질문과 요청을 제출할 수 있습니다.
