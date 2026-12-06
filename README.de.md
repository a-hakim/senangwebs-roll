# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

Eine leichte, reaktionsschnelle Rollbibliothek zum Erstellen mobiler Medienrollen ähnlich wie Instagram Reels oder YouTube Shorts.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## Eigenschaften

- ** Mehrere Medientypen**: Unterstützung für Bilder, Videos und benutzerdefinierte HTML-Inhalte
- **Two Initialisierungsmethoden**: HTML-Datenattribute oder JavaScript-API
- **Touch & Keyboard Navigation**: Schwenkgebote und Pfeilschlüsselunterstützung
- **Seamless Infinite Scrolling**: Natürliche Wrap-Around-Animierung beim Looping (wie Instagram Reels)
- **Smart Autoplay**: Automatisch aktiviert Looping für kontinuierliche Wiedergabe
- **Mouse Drag & Wheel Support**: Vollständige Desktop-Navigation mit Maus-Strahlen
- **Customizable**: Flexible Konfiguration für Aspektverhältnisse, Autoplay, Looping und mehr
- **Lightweight & Responsive**: Optimiert sowohl für mobile als auch für Desktopgeräte
- **No Abhängigkeiten**: Rein Vanille JavaScript, keine externen Bibliotheken erforderlich
- **Event System**: Maßgeschneiderte Ereignisse zur vollständigen Kontrolle des Rollverhaltens
- **Verfügbarkeit**: Kennzeichnete Folien, Inertheit bei inaktiven Folien; Tastaturnavigation und reduzierte Bewegungsunterstützung

<a id="quick-start"></a>
## Ein schneller Start

### Installation

Installation ab npm:

```bash
npm install senangwebs-roll
```

Das Paket enthält TypeScript-Erklärungen für die Konfiguration, die Art der Elemente und die öffentlichen Methoden.

Für CommonJS bleibt der bestehende Konstruktor-Export verfügbar: `const SWR = require('senangwebs-roll')`.

Oder fügen Sie die zusammengestellten CSS- und JS-Dateien direkt in Ihr HTML ein:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

Für ein TypeScript- oder gebündeltes JavaScript-Projekt:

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
### Methode 1: JavaScript API (empfohlen)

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
### Methode 2: HTML-Datenattribute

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
## Konfigurationsoptionen

| Auswahl | Typ | Standard | Beschreibung |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | Das Aspektverhältnis der Rolle (z. B. "9:16", "16:9", "1:1") |
| `loop` | boolean | `false` | Ein Unendliches Schleife durch Elemente zu aktivieren (automatisch aktiviert, wenn `autoplay` ist wahr) |
| `autoplay` | boolean | `false` | Autoplay-Start automatisch auf Last (automatisch aktiviert `loop` wenn nicht ausdrücklich festgelegt) |
| `autoplayInterval` | number | `5000` | Zeit zwischen den Autoplay-Slides (Millisekunden) |
| `enableKeyboard` | boolean | `true` | Navigation mit Pfeilschlüssel aktivieren |
| `enableTouch` | boolean | `true` | Aktivieren Sie die Navigation mit dem Gesten |
| `enableWheel` | boolean | `true` | Möuschenrad-Navigation aktivieren |
| `enableMouseDrag` | boolean | `true` | Möuschen Drag-Navigation aktivieren |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | Pause der Autoplay bei der Benutzerinteraktion |
| `autoplayResumeDelay` | number | `3000` | Verzögerung vor der Wiederaufnahme des Autoplay (Millisekunden) |
| `transitionDuration` | number | `350` | Animierungsdauer für Slides (Milisekunden) |
| `swipeThreshold` | number | `50` | Mindest-Swipe-Distanz zur Auslösung der Navigation (Pixel) |

<a id="data-attribute-configuration"></a>
### Konfiguration der Datenattribute

Verwenden Sie HTML-Datenattribute für die Konfiguration:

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
## Referenz der API

<a id="methods"></a>
### Methoden

#### Navigation

- **`next()`** - Navigieren Sie zum nächsten Artikel
- **`prev()`** - Navigieren Sie zu dem vorherigen Artikel
- **`goTo(index)`** - Überspringen zu einem spezifischen Artikelindex

<a id="item-management"></a>
#### Artikelverwaltung

- **`addItem(item, index)`** - Neue Artikel in die Rolle hinzugefügt (optional bei spezifischem Index)
- **`removeItem(index)`** - Entfernen Sie den Artikel auf der Liste
- **`getCurrentIndex()`** - Erhalten Sie den aktuellen aktiven Artikelindex
- **`getTotalItems()`** - Erhalten Sie die Gesamtzahl der Artikel

<a id="playback-control"></a>
#### Wiedergabekontrolle

- **`play()`** - Auto-Spiel starten .
- **`pause()`** - Pause Autoplay
- **`isPlaying()`** - Überprüfen Sie, ob das Autoplay aktiv ist

<a id="event-system"></a>
#### Veranstaltungssystem

- **`on(event, callback)`** - Abonnieren Sie das Event
- **`off(event, callback)`** - Abmeldung von Event
- **`getConfig()`** - Erhalten Sie die aktuelle Konfiguration

<a id="lifecycle"></a>
#### Lebenszyklus

- **`destroy()`** - Löschen Sie laufende Arbeiten, pausieren Sie verwaltete Videos, entfernen Sie die Handlers und wiederherstellen Sie die ursprünglichen DOM-Knoten und Eigentumsattribute
- **`SWR.getInstance(selector)`** - Erhalten Sie eine bestehende Instanz oder `null`
- **`SWR.initAll(root?)`** - Initialisieren Sie `[data-swr]`-Elemente in einem Dokument oder Unterbaum und geben Sie ihre Instanzen zurück

<a id="events"></a>
### Ereignisse

- **`initialized`** - In einer Mikrotaske nach der Initialisierung ausgegeben; sofort nach dem Bau abonniert
- **`navigationChanged`** - bei Änderungen des aktiven Bestands ausgegeben
- **`slideStarted`** - Ausgestrahlt, wenn die Animation von Folien beginnt
- **`slideCompleted`** - Ausgestoßen, wenn die Animation von Folien abgeschlossen ist
- **`autoplayStart`** - Ausgestrahlt beim Autoplaystart
- **`autoplayPause`** - Ausgestrahlt bei Autoplay-Pausen
- **`autoplayTick`** - Bei jedem Autoplay-Intervalltick ausgegeben
- **`autoplayPausedTemporarily`** - Ausgestrahlt bei vorübergehender Autoplay-Pause
- **`swipeDetected`** - Emissiert, wenn ein Schleifen erkannt wird
- **`tapDetected`** - Emissiert, wenn ein Tapp entdeckt wird (Autoplay-Toggles)
- **`keyboardEvent`** - Ausgestrahlt auf Tastaturinteraktion
- **`wheelDetected`** - Bei Verwendung von Mausrädern emittiert
- **`dragDetected`** - Emissiert, wenn Mausträgung erkannt wird
- **`beforeRender`** - Vor der Ausgabe des Artikels
- **`afterRender`** - Ausgestellt nach der Verleihung der Artikel
- **`itemAdded`** - bei Hinzufügen ausgestellt
- **`itemRemoved`** - bei Entfernung des Gegenstands ausgegeben
- **`itemUpdated`** - bei der Aktualisierung des Artikels ausgestellt
- **`itemsCleared`** - Erhältlich, wenn alle Elemente freigegeben sind
- **`mediaPlaybackError`** - Mit `{ index, error }` wenn die automatische Wiedergabe des aktiven Videos abgelehnt wird
- **`destroy`** - Einmal nach der Reinigung ausgestellt, bevor die Abonnements abgeschlossen werden

<a id="item-object-structure"></a>
### Artikel Objektsstruktur

<a id="video-item"></a>
#### Video-Artikel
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
#### Bild-Artikel
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### HTML-Artikel
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## Initialisierung und Lebenszyklus

Die UMD/CDN build initialisiert `[data-swr]` Markierung auf DOM bereit. Inländische ESM-Importe haben keine automatische DOM-Initialisierung oder globale Zuweisungen; `new SWR(...)` oder `SWR.initAll(document)` - Ich weiß nicht. Importe sind während der Server-Rendering sicher, aber die Konstruktion einer Instanz erfordert einen Browser-DOM.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

Konfigurationsvorrang ist Standard → JavaScript-Optionen → Datenattribute. Bestehende DOM-Slide haben Vorrang gegenüber konfiguriertem `items`. Duplicate-Konstruktion stellt die bestehende Instanz zurück und setzt keine neuen Optionen an. Zerstören Sie die Instanz, bevor Sie sie neu konfigurieren. Das neu eingeführte Markup wird durch einen anderen ausdrücklichen `SWR.initAll(subtree)`-Anruf initialisiert.

Die Navigation während einer aktiven Übergangsphase wird ignoriert, bevor sich der Zustand ändert. Der Punkt insertion/removal regelt den Übergang, aktualisiert die tatsächlichen DOM-Knoten und bewahrt, wenn möglich, den aktiven Punkt. Bei der Entfernung des aktiven Postens wird der nächste Posten oder der vorherige Posten am Ende ausgewählt. Ungültige navigation/removal-Index sind unwirksam; ungültige Einfügungspositionen werden angefügt. Leere und einzelne Rollen laufen nicht automatisch.

<a id="video-playback-and-trusted-html"></a>
## Videowiedergabe und vertrauenswürdiger HTML

Autoplay (`play()`/`pause()`) ist getrennt von den Video-Artikeln `autoplay` Die Option. SWR ein Video automatisch nur dann abgespielt wird, wenn seine Folien aktiviert sind und das Video eine Autoplay anfordert. Es pausiert versteckte Videos und schaltet die automatische Wiedergabe aus, wenn das Dokument oder der Roll versteckt ist. Ein abgelehntes `video.play()` Emissionen `mediaPlaybackError`Es wird nie zu einer unverhandelten Ablehnung eines Versprechens. Verwenden Sie für das mobile Autoplay gedämpftes Inline-Video und halten Sie die nativen Kontrollen zur Verfügung, wenn das Wiedergeben eine Benutzerinteraktion erfordert.

benutzerdefinierte HTML `content` wird als vertrauenswürdige Markierung eingefügt. **SWR HTML nicht entweiht.** Benutzergenerierte oder externe Inhalte zu entsorgen, bevor sie an SWR. DOM-Slides behalten ihre ursprünglichen Knoten und Anwendungshörer.

Gesture beginnt auf Links, Formularen, bearbeitbaren Inhalten, native Medien-Steuerungen oder `[data-swr-ignore]` sind für diese Steuerungen reserviert. Setzen Sie die `controls: false` eines Videoelementes ein, wenn die gesamte Videoberfläche Roll-Gest akzeptieren sollte. Das Pinch Zoom ist erlaubt. Touch-Derivierter Klicks werden dedupliziert. Schaltflächen auf der Tastatur richten sich an die fokussierte Rolle, wobei die Rückschlagrolle außerhalb einer anderen Rolle hover wird; editable/control-Zielschlüssel behalten ihre Schlüssel.

<a id="seamless-infinite-scrolling"></a>
## Unerschlossenes unendliches Scrollen

SWR verfügt über intelligente Wrap-Around-Animierung, die eine natürliche, kontinuierliche Scroll-Erfahrung wie Instagram Reels erzeugt:

- **Natural Direction**: Beim Aufschleifen des letzten Gegenstands geht es reibungslos nach oben bis zum ersten Gegenstand weiter (nicht auf den Sprung nach unten)
- **Intuitive Flow**: Bei der Abfahrt nach unten auf dem ersten Posten geht es reibungslos bis zum letzten Posten nach unten weiter
- **Automatische Schleife**Wenn: `autoplay: true` ist eingestellt, `loop` ist automatisch für kontinuierliche Wiedergabe aktiviert
- **Seamless Transitions**: Verwendet optimierte CSS-Transformationen für glatte, GPU-beschleunigte Animationen

<a id="how-it-works"></a>
### Wie es funktioniert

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
## Beispiele

<a id="example-1-basic-setup-with-autoplay"></a>
### Beispiel 1: Grundeinstellung mit Autoplay

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### Beispiel 2: Manuelle Schleife-Steuerung

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### Beispiel 3: Ereignisbearbeitung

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
### Beispiel 4: Dynamisches Inhaltsmanagement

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
### Beispiel 5: Vollfunktions-Setup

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
### Beispiel 6: Styling nach Maßgabe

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
## Navigationssteuerungen

<a id="keyboard"></a>
### Tastatur
- **Pfeil nach unten** / **Pfeil nach rechts** - Nächster Artikel
- **Der Pfeil ist hoch** / **Pfeil links** - Vorherige Artikel
- ** Space** - Zugeben Autoplay

### Touch/Mouse
- **Schieben Sie nach oben** / **Ziehen Sie nach oben** - Nächster Artikel
- **Ziehen Sie nach unten** / **Ziehen Sie nach unten** - Vorherige Artikel
- **Tap/Click** - Zugeben Autoplay
- **Mausrad Up** - Vorheriger Artikel
- **Mouse Wheel Down** - Nächster Artikel

<a id="responsive-behavior"></a>
## Reaktionsmäßiges Verhalten

Die Rollen skalieren bis zur Behälterbreite und halten eine feste **9:16** Standardisierte Bildverhältnis sowohl für Mobilgeräte als auch für Desktops. Konfiguration `aspectRatio` (z. B. `16:9` oder `1:1`) eine andere feste Verhältnis wählen. Die automatische Verhältnisüberschaltung auf Basis von Bruchpunkten ist nicht Teil von v1.

<a id="important-behaviors"></a>
## Wichtige Verhaltensweisen

<a id="autoplay-and-loop"></a>
### Autoplay und Loop
- Wenn `autoplay: true` ist eingestellt, `loop` wird automatisch aktiviert (es sei denn, es ist ausdrücklich festgelegt: `false`)
- Dies sorgt für eine kontinuierliche Wiedergabe ohne auf den letzten Punkt zu stoppen
- Um die automatische Schleife zu deaktivieren, setzen Sie ausdrücklich `loop: false` in Ihrer Konfiguration

<a id="seamless-wrap-animation"></a>
### Nahtlose Wrap-Animation
- Bei `loop: true` verwendet die Navigation vom letzten Element zum ersten (oder umgekehrt) eine nahtlose Animation
- Die Animationsrichtung entspricht der Geste des Benutzers für eine intuitive Erfahrung
- Schieben Sie auf den letzten Punkt → weiter nach oben bis zum ersten Punkt
- Schieben Sie auf dem ersten Element → weiter nach unten bis zum letzten

<a id="interaction-pausing"></a>
### Interaktionspause
- Bei `enableAutoplayPauseOnInteraction: true` pausieren die Benutzerinteraktionen (Swipe, Tap, Tastatur, Rad, Ziehen) vorübergehend das Autoplay
- Autoplay wird nach `autoplayResumeDelay` Millisekunden wieder aufgenommen
- Tap/click auf der nichtinteraktiven Rolloberfläche Schalter Autoplay on/off
- `pause()` annulliert die vorübergehende Wiederaufnahme; das nicht-looping Autoplay hört bei der letzten Folie auf
- Die Sichtbarkeitssuspension setzt nur das vor der Suspendierung angeforderte Wiedergeben ein.

<a id="accessibility"></a>
## Zugänglichkeit

- Navigationsunterstützung für Tastatur (Pfeiltasten)
- Auf jeder Rolle ist ein `aria-label` oder `aria-labelledby` anzugeben.
- Inaktiver Schieber verwenden `inert` und `aria-hidden`; der Fokus bewegt sich auf die Rolle, wenn seine aktive Steuerung verschwindet
- Die manuelle Navigation wird durch eine höfliche Live-Region angekündigt.
- Native Links, Formulare, bearbeitbare Inhalte und Video-Steuerungen erhalten die Eingabeverarbeitung
- Hochkontraststil und sofortige Übergangsformen unter `prefers-reduced-motion`

<a id="browser-support"></a>
## Browserunterstützung

- Chrome/Edge (letzte)
- Firefox (letzte)
- Safari (letzte)
- mobile Browser (iOS Safari, Chrome Mobile)

<a id="license"></a>
## Lizenz

MIT-Lizenz

<a id="contributing"></a>
## Mitwirkung

Beiträge sind willkommen! Bitte fühlen Sie sich frei, Fragen einzureichen und Anfragen abzuziehen.
