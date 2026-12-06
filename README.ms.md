# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

Pustaka roll ringan dan responsif untuk membuat roll media seperti mudah alih yang serupa dengan Instagram Reels atau YouTube Shorts.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## ciri-ciri

- **Multiple Media Type**: Sokongan untuk imej, video, dan kandungan HTML tersuai
- **Two Methods Initialization**: Atribut data HTML atau API JavaScript
- **Touch & Keyboard Navigation**: Gerak gesik dan sokongan kunci panah
- **Seamless Infinite Scrolling**: Animasi semula jadi ketika mengelilingi (seperti Instagram Reels)
- **Smart Autoplay**: Secara automatik mengaktifkan looping untuk pemacuan berterusan
- **Mouse Drag & Wheel Support**: Navigasi desktop penuh dengan drag dan roda mouse
- **Customizable**: Konfigurasi fleksibel untuk nisbah aspek, bermain automatik, looping, dan banyak lagi
- **Lightweight & Responsive**: Dioptimumkan untuk peranti mudah alih dan desktop
- **No Dependencies**: JavaScript vanila tulen, tidak memerlukan pustaka luaran
- **Event System**: Acara tersuai untuk kawalan penuh terhadap tingkah laku roll
- **Accessibility**: slaid berlabel, inertness slaid yang tidak aktif, navigasi papan kekunci, dan sokongan gerak yang dikurangkan

<a id="quick-start"></a>
## Permulaan Cepat

<a id="installation"></a>
### Pemasangan

Pemasangan dari npm:

```bash
npm install senangwebs-roll
```

Pakej ini merangkumi deklarasi TypeScript untuk konfigurasi, jenis item, dan kaedah awam.

Untuk CommonJS, eksport pembina yang sedia ada masih tersedia: `const SWR = require('senangwebs-roll')`.

Atau sertakan fail CSS dan JS yang dikompilasi secara langsung dalam HTML anda:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

Untuk projek TypeScript atau JavaScript bundled:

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
### Kaedah 1: API JavaScript (Dianjurkan)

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
### Kaedah 2: Atribut Data HTML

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
## Pilihan konfigurasi

| Pilihan | Jenis | Default | Penerangan |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | Rasio aspek roll (misalnya, '9:16', '16:9', '1:1') |
| `loop` | boolean | `false` | Membolehkan loop tanpa akhir melalui item (membolehkannya secara automatik apabila `autoplay` betul) |
| `autoplay` | boolean | `false` | Mulakan permainan automatik pada beban (membolehkannya secara automatik `loop` jika tidak ditetapkan secara jelas) |
| `autoplayInterval` | number | `5000` | Masa antara slaid autoplay (milidetik) |
| `enableKeyboard` | boolean | `true` | Membolehkan navigasi kunci panah |
| `enableTouch` | boolean | `true` | Membolehkan navigasi gesit gesit |
| `enableWheel` | boolean | `true` | Mengaktifkan navigasi roda tetikus |
| `enableMouseDrag` | boolean | `true` | Membolehkan navigasi drag mouse |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | Hentikan permainan automatik pada interaksi pengguna |
| `autoplayResumeDelay` | number | `3000` | Penundaan sebelum memulakan semula permainan automatik (milidetik) |
| `transitionDuration` | number | `350` | Tempoh animasi untuk slaid (millisecond) |
| `swipeThreshold` | number | `50` | Jarak geser minimum untuk mencetuskan navigasi (pixel) |

<a id="data-attribute-configuration"></a>
### Tetapan Atribut Data

Gunakan atribut data HTML untuk konfigurasi:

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
## Referensi API

<a id="methods"></a>
### Kaedah

<a id="navigation"></a>
#### Navigasi

- **`next()`** - Navigasi ke item seterusnya
- **`prev()`** - Navigasi ke item sebelumnya
- **`goTo(index)`** - Melompat ke indeks item tertentu

<a id="item-management"></a>
#### Pengurusan Item

- **`addItem(item, index)`** - Tambah item baru ke dalam roll (secara pilihan pada indeks tertentu)
- **`removeItem(index)`** - Hapus item di indeks
- **`getCurrentIndex()`** - Dapatkan indeks item aktif semasa
- **`getTotalItems()`** - Dapatkan jumlah item

<a id="playback-control"></a>
#### Pengendalian puter

- **`play()`** - Mulakan permainan automatik
- **`pause()`** - Hentikan permainan automatik
- **`isPlaying()`** - Periksa jika autoplay aktif

<a id="event-system"></a>
#### Sistem Acara

- **`on(event, callback)`** - Langganan acara
- **`off(event, callback)`** - Hapus pendaftaran daripada acara
- **`getConfig()`** - Dapatkan konfigurasi semasa

<a id="lifecycle"></a>
#### Kitaran hayat

- **`destroy()`** - Batalkan kerja yang sedang menunggu, hentikan video yang dikendalikan, hapus pengendali, dan memulihkan nod DOM asal dan atribut milik
- **`SWR.getInstance(selector)`** - Dapatkan contoh yang ada atau `null`
- **`SWR.initAll(root?)`** - Mulakan `[data-swr]` elemen dalam dokumen atau subtree dan mengembalikan contohnya

<a id="events"></a>
### Acara

- **`initialized`** - dikeluarkan dalam tugas mikro selepas inisialisasi; langganan segera selepas pembinaan
- **`navigationChanged`** - Diedarkan apabila item aktif berubah
- **`slideStarted`** - Diemiti apabila animasi slaid bermula
- **`slideCompleted`** - Dipancarkan apabila animasi slaid selesai
- **`autoplayStart`** - Dipancarkan apabila permainan automatik bermula
- **`autoplayPause`** - Dipancarkan apabila berhenti bermain automatik
- **`autoplayTick`** - Dipancarkan pada setiap titik interval permainan automatik
- **`autoplayPausedTemporarily`** - Dipancarkan apabila pemacu automatik berhenti sementara
- **`swipeDetected`** - Dipancarkan apabila mengesan geser
- **`tapDetected`** - Dipancarkan apabila ketetapan dikesan (penggalan automatik toggles)
- **`keyboardEvent`** - Dipancarkan pada interaksi papan kekunci
- **`wheelDetected`** - Dipancarkan apabila roda tetikus digunakan
- **`dragDetected`** - Dipancarkan apabila tarikan tetikus dikesan
- **`beforeRender`** - dikeluarkan sebelum item dicerna
- **`afterRender`** - dikeluarkan selepas penyenaraian barangan
- **`itemAdded`** - dikeluarkan apabila item ditambah
- **`itemRemoved`** - dikeluarkan apabila item dikeluarkan
- **`itemUpdated`** - dikeluarkan apabila item dikemas kini
- **`itemsCleared`** - dikeluarkan apabila semua item dibersihkan
- **`mediaPlaybackError`** - Dipancarkan dengan `{ index, error }` apabila permainan automatik video aktif ditolak
- **`destroy`** - dikeluarkan sekali selepas pembersihan, sebelum langganan dibersihkan

<a id="item-object-structure"></a>
### Item Struktur Objek

<a id="video-item"></a>
#### Item Video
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
#### Item Imej
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### Item HTML
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## Inisialisasi dan Kitaran Kehidupan

Mereka UMD/CDN membina memulakan `[data-swr]` Markup pada DOM siap. Import ESM asli tidak mempunyai inisialisasi DOM automatik atau penugasan global; `new SWR(...)` atau `SWR.initAll(document)` secara jelas. Import selamat semasa penggambaran pelayan, tetapi membina contoh memerlukan DOM pelayar.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

Keutamaan konfigurasi adalah lalai → pilihan JavaScript → atribut data. Slide DOM yang ada mempunyai keutamaan atas `items` yang dikonfigurasi. Pembinaan berganda mengembalikan contoh yang ada dan tidak menggunakan pilihan baru. Membinasakan contoh sebelum mengkonfigurasi semula. Markup yang baru dimasukkan dimulakan dengan panggilan `SWR.initAll(subtree)` yang jelas.

Navigasi semasa peralihan aktif diabaikan sebelum perubahan keadaan. Item insertion/removal menyelesaikan peralihan, mengemas kini nod DOM sebenar, dan mengekalkan item aktif apabila mungkin. Menghapuskan item aktif memilih item seterusnya, atau item sebelumnya di akhir. Indeks navigation/removal yang tidak sah tidak berfungsi; kedudukan penempatan yang tidak sah ditambahkan. Roll kosong dan slide tunggal tidak menjalankan slide autoplay.

<a id="video-playback-and-trusted-html"></a>
## Memutar Video dan HTML yang boleh dipercayai

Autoplay slaid (`play()`/`pause()`) adalah berasingan dari setiap item video `autoplay` Pilihan. SWR memutar video secara automatik hanya apabila slaidnya aktif dan video itu meminta autoplay. Ia menghentikan video yang tersembunyi dan menangguhkan pemutaran automatik apabila dokumen atau gulungan disembunyikan. A ditolak `video.play()` emisi `mediaPlaybackError`; ia tidak pernah menjadi penolakan janji yang tidak diuruskan. Gunakan video dalam talian yang dimatikan untuk permainan automatik mudah alih, dan simpan kawalan asli tersedia apabila permainan mungkin memerlukan interaksi pengguna.

HTML Sesuai `content` dimasukkan sebagai tanda yang dipercayai. **SWR tidak membersihkan HTML.** Menghapuskan kandungan yang dihasilkan pengguna atau luaran sebelum menghantarnya ke SWR. Slide DOM mengekalkan nod asalnya dan pendengar aplikasi.

Gesture bermula pada pautan, borang, kandungan yang boleh diedit, kawalan media asli, atau `[data-swr-ignore]` disediakan untuk kawalan tersebut. Tentukan `controls: false` item video apabila seluruh permukaan videonya harus menerima gerakan roll. Memperlukan zoom. Klik yang dihasilkan sentuh diketik. Pendekatan papan kekunci menargetkan gulungan yang terfokus, dengan hover fallback di luar gulungan lain; sasaran editable/control mengekalkan kunci mereka.

<a id="seamless-infinite-scrolling"></a>
## Pergelangan tanpa batas yang mulus

SWR mempunyai animasi bulat pintar yang mewujudkan pengalaman menggulir semula jadi dan berterusan seperti Instagram Reels:

- **arah semula jadi**: Apabila menggeser item terakhir, ia terus lancar ke atas ke item pertama (tidak melompat ke bawah)
- **Intuitive Flow**: Apabila menggeser ke bawah pada item pertama, ia terus lancar ke bawah ke item terakhir
- **Loop Otomatik**Apabila: `autoplay: true` ditetapkan, `loop` diaktifkan secara automatik untuk pemacuan berterusan
- **Seamless Transitions**: Menggunakan transformasi CSS yang dioptimumkan untuk animasi yang lancar, GPU dipercepat

<a id="how-it-works"></a>
### Bagaimana Ia Berfungsi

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
## Contoh

<a id="example-1-basic-setup-with-autoplay"></a>
### Contoh 1: Tetapan Dasar dengan Autoplay

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### Contoh 2: Pengendalian Loop Manual

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### Contoh 3: Pengurusan Acara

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
### Contoh 4: Pengurusan Kandungan Dinamis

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
### Contoh 5: Tetapan Fitur Lengkap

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
### Contoh 6: Gaya Sesuai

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
## Kawalan Navigasi

### Keyboard
- **Tanah ke bawah** / **Arrow Kanan** - Item seterusnya
- **Tembak Up** / **Panah Kiri** - Item terdahulu
- **Space** - Toggle autoplay

### Touch/Mouse
- **Pindahkan ke atas** / **Tarik ke atas** - Item seterusnya
- **Menggeser ke bawah** / **Seret ke bawah** - Item terdahulu
- **Tap/Click** - Toggle autoplay
- **R roda tikus Up** - Item sebelumnya
- **R roda Mouse Down** - Item seterusnya

<a id="responsive-behavior"></a>
## Perilaku yang Responsif

Roll skala ke lebar bekas dan mengekalkan tetap **9:16** Rasio aspek secara lalai pada kedua-dua mudah alih dan desktop. Pengatur `aspectRatio` (contohnya, `16:9` atau `1:1`) untuk memilih nisbah tetap lain. Pertukaran nisbah berasaskan titik pecah automatik bukan sebahagian daripada v1.

<a id="important-behaviors"></a>
## Perilaku Penting

<a id="autoplay-and-loop"></a>
### Autoplay dan Loop
- Bila `autoplay: true` ditetapkan, `loop` diaktifkan secara automatik (kecuali secara jelas ditetapkan kepada `false`)
- Ini memastikan pemutaran berterusan tanpa berhenti pada item terakhir
- Untuk menonaktifkan loop automatik, tentukan secara jelas `loop: false` dalam konfigurasi anda

<a id="seamless-wrap-animation"></a>
### Animasi Wrap Tanpa Cecair
- Apabila `loop: true`, menavigasi dari item terakhir ke item pertama (atau sebaliknya) menggunakan animasi yang lancar
- Arahan animasi sesuai dengan isyarat pengguna untuk pengalaman intuitif
- Menggeser ke atas pada item terakhir → terus ke atas ke item pertama
- Menggeser ke bawah pada item pertama → terus ke bawah ke item terakhir

<a id="interaction-pausing"></a>
### Perhentian interaksi
- Apabila `enableAutoplayPauseOnInteraction: true`, interaksi pengguna (swipe, ketuk, papan kekunci, roda, seret) sementara berhenti bermain automatik
- Permainan automatik dilanjutkan selepas millisecond `autoplayResumeDelay`
- Tap/click pada pengalihan permukaan roll yang tidak interaktif on/off
- `pause()` secara eksplisit membatalkan permulaan sementara; permainan automatik tanpa loop berhenti pada slaid terakhir
- Suspensi visibiliti hanya meneruskan pemutaran yang diminta sebelum penangguhan

<a id="accessibility"></a>
## Aksesibiliti

- Sokongan navigasi papan kekunci (butang panah)
- Label kawasan dan slaid; memberikan `aria-label` atau `aria-labelledby` pada setiap gulungan
- Slide tidak aktif menggunakan `inert` dan `aria-hidden`; fokus bergerak ke gulungan apabila kawalan aktifnya hilang
- Navigasi manual diumumkan melalui kawasan hidup sopan
- Pautan asli, borang, kandungan yang boleh diedit, dan kawalan video mengekalkan pengendalian input
- Gaya kontras tinggi dan peralihan segera di bawah `prefers-reduced-motion`

<a id="browser-support"></a>
## Sokongan penyemak imbas

- Chrome/Edge (akhir)
- Firefox (terakhir)
- Safari (akhir)
- Penyemak imbas mudah alih (iOS Safari, Chrome Mobile)

<a id="license"></a>
## Lesen

Lisensi MIT

<a id="contributing"></a>
## Mempunyai sumbangan

Sumbangan dialu-alukan! Sila bebas menghantar isu dan menarik permintaan.
