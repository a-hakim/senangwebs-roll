# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

インスタグラム・リルズやYouTubeショートのようなモバイル型メディアロールを作成するための軽量で対応可能なロールライブラリー.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## 特徴

- **Multiple Media Types**:画像,ビデオ,カスタム HTMLコンテンツのサポート
- **Two 初期化方法**: HTML データ属性または JavaScript API
- **Touch & Keyboard Navigation**: スイップジェストと矢印鍵のサポート
- **Seamless Infinite Scrolling**: ループするときに自然に巻き回りしたアニメーション (Instagram Reelsのように)
- **Smart Autoplay**: 連続再生のためのループを自動的に有効にする
- **Mouse Drag & Wheel Support**: マウスのドラッグとホイールのスクロールで完全なデスクトップナビゲーション
- **Customizable**: アスペクト比,オートプレイ,ルーピングなどに柔軟な設定
- **Lightweight & Responsive**: モバイルおよびデスクトップデバイスの両方に最適化
- **No 依存性**:純粋なヴァニル・JavaScript,外部ライブラリは必要ありません
- **Event System**: ロール動作を完全に制御するためのカスタムイベント
- ** アクセシビリティ**:ラベル付きスライド,無効なスライドの惰性,キーボードナビゲーション,および運動サポートが減少

<a id="quick-start"></a>
## 迅速なスタート

<a id="installation"></a>
### 設置

npmからインストールする

```bash
npm install senangwebs-roll
```

パッケージには,その構成,アイテムタイプ,および公開方法に関するTypeScript宣言が含まれています.

CommonJSでは,既存のコンストラクター輸出は `const SWR = require('senangwebs-roll')`として利用できます.

または,コンパイルされた CSS と JS ファイルを直接 HTML に追加します:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

タイプスクリプトまたはバンドされたJavaScriptプロジェクト:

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
### メソッド 1: JavaScript API (推奨)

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
### 方法 2: HTML データ属性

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
## 構成オプション

| 選択肢 | タイプ | デフォルト | 記述 |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | ロールの面比 (例えば"9:16"",16:9"",1:1") |
| `loop` | boolean | `false` | 項目を通過する無限のループを有効にします (自動で有効化すると `autoplay` 真実である) |
| `autoplay` | boolean | `false` | 自動再生を起動する (自動で有効にする) `loop` 明確に設定されていない場合) |
| `autoplayInterval` | number | `5000` | 自動再生スライド間の時間 (ミリ秒) |
| `enableKeyboard` | boolean | `true` | 矢印キーナビゲーションを有効にする |
| `enableTouch` | boolean | `true` | スイップジェストナビゲーションを有効にする |
| `enableWheel` | boolean | `true` | マウスのホイールナビゲーションを有効にする |
| `enableMouseDrag` | boolean | `true` | マウスドラッグナビゲーションを有効にする |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | ユーザーインタラクションの自動再生を停止する |
| `autoplayResumeDelay` | number | `3000` | 自動再生を再開する前の遅延 (ミリ秒) |
| `transitionDuration` | number | `350` | スライドのアニメーション期間 (ミリ秒) |
| `swipeThreshold` | number | `50` | ナビゲーションを誘発する最小スイップ距離 (ピクセル) |

<a id="data-attribute-configuration"></a>
### データ属性設定

設定のために HTML データ属性を使用します:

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
## API参照

<a id="methods"></a>
### 方法

<a id="navigation"></a>
#### 航行

- **`next()`** - 次の項目に移動する
- **`prev()`** - 前項へ移動
- **`goTo(index)`** - 特定の項目指数へのジャンプ

<a id="item-management"></a>
#### 項目管理

- **`addItem(item, index)`** - ロールに新しい項目を追加する
- **`removeItem(index)`** - インデックスで項目を削除する
- **`getCurrentIndex()`** - 現在のアクティブアイテムインデックスを取得
- **`getTotalItems()`** - 商品の総数を取得する

<a id="playback-control"></a>
#### 再生制御

- **`play()`** - オートプレイを開始
- **`pause()`** - 自動再生を停止する
- **`isPlaying()`** - オートプレイが有効かどうかを確認する

<a id="event-system"></a>
#### イベントシステム

- **`on(event, callback)`** - イベントに登録する
- **`off(event, callback)`** - イベントの登録をキャンセル
- **`getConfig()`** - 現在の設定を取得

<a id="lifecycle"></a>
#### ライフサイクル

- **`destroy()`** - 待機中の作業をキャンセル,管理されたビデオを一時停止し,ハンドラーを削除し,元のDOMノードと所有する属性を復元します
- **`SWR.getInstance(selector)`** - 既存のインスタンスを取得または `null`
- **`SWR.initAll(root?)`** - ドキュメントまたはサブツリーの`[data-swr]`要素を初期化して,そのインスタンスを返します

<a id="events"></a>
### 出来事

- **`initialized`** - 初期化後にマイクロタスクで発行された;建設後すぐに登録
- **`navigationChanged`** - アクティブ項目変更時に発行される
- **`slideStarted`** - スライドアニメーションが開始されたときに放出される
- **`slideCompleted`** - スライドアニメーションが完了したときに排出される
- **`autoplayStart`** - オートプレイ開始時に発射される
- **`autoplayPause`** - オートプレイ停止時に放出される
- **`autoplayTick`** - 自動再生間隔の各タックで発射される
- **`autoplayPausedTemporarily`** - オートプレイが一時的に停止するときに送信される
- **`swipeDetected`** - スワイプが検出されたときに排出される
- **`tapDetected`** - タップが検出されたときに放出される (自動再生を集める)
- **`keyboardEvent`** - キーボードの相互作用で送信される
- **`wheelDetected`** - マウスの車輪を使用すると排出される
- **`dragDetected`** - マウスドラッグが検出されたときに排出される
- **`beforeRender`** - 項目のレンダリング前に発行された
- **`afterRender`** - 項目のレンダリング後に発行される
- **`itemAdded`** - 項目追加時に発行される
- **`itemRemoved`** - 項目を削除する際に発行される
- **`itemUpdated`** - 項目更新時に発行される
- **`itemsCleared`** - すべての項目を清算すると発行される
- **`mediaPlaybackError`** - アクティブビデオ自動再生が拒否された場合,`{ index, error }`と送信される
- **`destroy`** - 清掃後,購読のクリア前に一度発行

<a id="item-object-structure"></a>
### 項目のオブジェクト構造

<a id="video-item"></a>
#### ビデオアイテム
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
#### 画像アイテム
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### HTML項目
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## 初期化とライフサイクル

労働組合 UMD/CDN 初期化する `[data-swr]` DOMのマークアップは準備中です 国産ESM輸入には自動DOM初期化やグローバル割り当てがない. `new SWR(...)` または `SWR.initAll(document)` 明らかに 輸入はサーバーレンダリング中に安全ですが,インスタンスを構築するにはブラウザ DOMが必要です.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

設定優先順位はデフォルト → JavaScript オプション → データ属性です. 既存のDOMスライドは,設定された`items`よりも優先されます. 複製構造は既存のインスタンスを返却し,新しいオプションを適用しない. 再構成する前にインスタンスを破壊する. 新たに挿入されたマークアップは,別の明示的な `SWR.initAll(subtree)` コールによって初期化されます.

アクティブ移行中のナビゲーションは状態変化の前に無視されます. insertion/removal項目は移行を解決し,実際のDOMノードを更新し,可能な限りアクティブ項目を保存します. アクティブ項目を削除すると,次の項目を選択するか,最後に前の項目を選択します. 有効でない navigation/removal インデックスは何もありません. 空きと単幻灯片のロールは,スライド自動再生を実行しません.

<a id="video-playback-and-trusted-html"></a>
## ビデオ再生 と 信頼 的 な HTML

スライド自動再生 (`play()`/`pause()`) は,各ビデオアイテムの `autoplay`オプションから分離されています. SWRは,スライドがアクティブで,そのビデオが自動再生を要求するときにのみ自動的にビデオを再生します. ドキュメントやロールが隠されたとき,隠されたビデオを停止し,自動的に再生を停止します. 拒絶された`video.play()`は `mediaPlaybackError`を放出する.それは決して処理されていない約束の拒絶になることはない. モバイル自動再生のために静止されたインラインビデオを使用し,再生がユーザーインタラクションを必要とする場合,ネイティブコントロールを利用可能にしておく.

カスタム HTML `content` 信頼されるマークアップとして挿入されます. **SWR HTMLを消毒しない.** ユーザが作成したコンテンツや外部コンテンツを SWR. DOM スライドは元のノードとアプリケーションのリスナーを保持します.

リンク,フォーム,編集可能なコンテンツ,ネイティブメディアコントロール,または `[data-swr-ignore]`でジェストが開始されます. ビデオアイテムの `controls: false` を設定する.そのビデオ表面全体がロールジェスチャーを受け入れなければならないとき. ピンチズームは許可されています. 触覚によるクリックは 倍増されます キーボードのショートカットでは,焦点ロールを対象とし,他のロールの外に浮転して倒れる. editable/controlのターゲットには鍵が留まります.

<a id="seamless-infinite-scrolling"></a>
## 無縫無限のスクロール

SWRは,インスタグラムのリールに似た自然な連続 scrolling体験を生み出すインテリジェントラウンドアニメーションを搭載しています.

- **自然方向**:最後の項目をスライップすると,最初の項目に滑らかに上り続けます (下りジャンプしない)
- **Intuitive Flow**: 最初の項目の上にスライドすると,最後の項目の下に滑らかに続く.
- **自動ループ**: いつ `autoplay: true` 設定されている. `loop` 自動で連続再生を有効にする
- **Seamless Transitions**: スムーズでGPU加速したアニメーションのために最適化されたCSS変換を使用

<a id="how-it-works"></a>
### 働き方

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
## 例

<a id="example-1-basic-setup-with-autoplay"></a>
### 例 1: 自動再生による基本設定

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### 例 2: 手動ループ制御

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### 例 3: イベント処理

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
### 例4: ダイナミックなコンテンツ管理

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
### 例 5: 全機能のセットアップ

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
### 例 6: カスタムスタイリング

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
## 航行制御

<a id="keyboard"></a>
### キーボード
- **矢を下ろす** / **矢印 右** - 次の項目
- **矢を上げ** / **左の矢** - 前項目
- **Space** - 自動再生を切り替える

### Touch/Mouse
- **上へ スイップ** / **引き上げ** - 次の項目
- **下にスライップする** / **下に引っ張る** - 前項目
- **Tap/Click** - 自動再生を切り替える
- **マウスホイール Up** - 前項
- **マウスホイールダウン** - 次の項目

<a id="responsive-behavior"></a>
## 反応 的 な 行動

ロールは容器の幅に縮小し,固定状態を維持する **9:16** デフォルトで,モバイルとデスクトップの両方でスペクトル比率. 設定 `aspectRatio` (例えば, `16:9` または `1:1`) は,別の固定比率を選択する. V1 の一部ではない.

<a id="important-behaviors"></a>
## 重要 な 行動

<a id="autoplay-and-loop"></a>
### オートプレイとループ
- `autoplay: true`を設定すると,`loop`が自動的に有効になります (明示的に `false`に設定されない限り)
- これは最後の項目に止まらずに連続的な再生を保証します
- 自動ループを無効にするには, `loop: false` を設定する

<a id="seamless-wrap-animation"></a>
### 縫い目のない包装アニメーション
- `loop: true`が最後の項目から最初の項目へ (または逆) 移動するとき,無縫なアニメーションを使用します
- アニメーションの方向は,直感的な体験のためにユーザーのジェストに一致する
- 前項 → 前項に上へ移動する
- 最初の項目の上にスイップダウン → 最後の項目の下に続きます

<a id="interaction-pausing"></a>
### 相互作用の停止
- `enableAutoplayPauseOnInteraction: true`では,ユーザーインタラクション (スワイプ,タップ,キーボード,ホイール,ドラッグ) が一時的に自動再生を停止します.
- `autoplayResumeDelay`ミリ秒後に自動再生を再開する
- Tap/click 非インタラクティブなロール表面のスイッチを自動再生 on/off
- `pause()` は一時的な再起動をキャンセルし,最後のスライドで無ループ自動再生が停止する
- 視力停止は,停止前に要求された再生のみを再開します

<a id="accessibility"></a>
## アクセシビリティ

- キーボードナビゲーションサポート (矢印鍵)
- 地域およびスライドラベル;各ロールに`aria-label`または`aria-labelledby`を表示する
- 動かないスライドは`inert`と`aria-hidden`を使用します.アクティブ制御が消えると,焦点がロールに移動します.
- 手動ナビゲーションは礼儀正しくライブ領域を通って発表されます
- 本来のリンク,フォーム,編集可能なコンテンツ,ビデオ制御は入力処理を維持します
- 高コントラストスタイルと`prefers-reduced-motion`の間接的な移行

<a id="browser-support"></a>
## ブラウザサポート

- Chrome/Edge (最新の)
- Firefox (最新の)
- サファリ (最後の)
- モバイルブラウザ (iOS Safari,Chrome Mobile)

<a id="license"></a>
## ライセンス

MITライセンス

<a id="contributing"></a>
## 貢献する

寄付は歓迎です 問題を提出し,要求を撤回してください.
