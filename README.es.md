# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

Una biblioteca de rollos ligera y receptiva para crear rollos de medios similares a los móviles, como Instagram Reels o YouTube Shorts.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## Características

- **Múltiples tipos de medios**: soporte para imágenes, videos y contenido HTML personalizado
- **Two Métodos de inicialización**: atributos de datos HTML o API JavaScript
- **Touch & Keyboard Navigation**: Gestos de deslizamiento y soporte de teclas de flecha
- **Seamless Infinite Scrolling**: Animación natural de envoltura alrededor cuando se hace un bucle (como Instagram Reels)
- **Smart Autoplay**: Habilita automáticamente el bucle para reproducción continua
- **Mouse Drag & Wheel Support**: Navegación completa del escritorio con arrastrar y desplazar la rueda del ratón
- **Customizable**: Configuración flexible para proporciones de aspecto, reproducción automática, bucle y más
- **Lightweight & Responsive**: Optimizado para dispositivos móviles y de escritorio
- **No Dependencias**: JavaScript de vainilla pura, no se requieren bibliotecas externas
- **Event System**: Eventos personalizados para el control completo del comportamiento de rodadura
- **Accesividad**: Diapositivas etiquetadas, inercia de diapositivas inactivas, navegación en teclado y soporte de movimiento reducido

<a id="quick-start"></a>
## Un comienzo rápido

<a id="installation"></a>
### Instalación

Instalar desde npm:

```bash
npm install senangwebs-roll
```

El paquete incluye declaraciones de TypeScript para su configuración, tipos de elementos y métodos públicos.

Para CommonJS, la exportación existente de los constructores sigue disponible: `const SWR = require('senangwebs-roll')`.

O incluir los archivos CSS y JS compilados directamente en su HTML:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

Para un proyecto TypeScript o JavaScript en conjunto:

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
### Método 1: API de JavaScript (recomendado)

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
### Método 2: Atributos de datos de HTML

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
## Opciones de configuración

| Opción | Tipo | Por defecto | Descripción |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | Proporción de aspecto del rollo (por ejemplo, "9:16", "16:9", "1:1") |
| `loop` | boolean | `false` | Habilitar un bucle infinito a través de los elementos (habilitado automáticamente cuando `autoplay` es verdad) |
| `autoplay` | boolean | `false` | Inicia la reproducción automática en carga (habilita automáticamente `loop` si no se establece explícitamente) |
| `autoplayInterval` | number | `5000` | Tiempo entre las diapositivas de reproducción automática (milessegundos) |
| `enableKeyboard` | boolean | `true` | Habilitar la navegación con la clave de flecha |
| `enableTouch` | boolean | `true` | Habilitar la navegación con gestos de deslizamiento |
| `enableWheel` | boolean | `true` | Habilitar la navegación de ruedas del ratón |
| `enableMouseDrag` | boolean | `true` | Habilitar la navegación arrastrada del ratón |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | Pausa de reproducción automática en la interacción del usuario |
| `autoplayResumeDelay` | number | `3000` | Retraso antes de reanudar la reproducción automática (milessegundos) |
| `transitionDuration` | number | `350` | Duración de la animación para las diapositivas (millisecondos) |
| `swipeThreshold` | number | `50` | Distancia mínima de deslizamiento para activar la navegación (pixeles) |

<a id="data-attribute-configuration"></a>
### Configuración de los atributos de datos

Utilice los atributos de datos HTML para la configuración:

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
## Referencia de la API

<a id="methods"></a>
### Métodos

<a id="navigation"></a>
#### Navegación

- **`next()`** - Navegar a la siguiente partida
- **`prev()`** - Navegar hacia el artículo anterior
- **`goTo(index)`** - Salto al índice de elementos específicos

<a id="item-management"></a>
#### Gestión de los elementos

- **`addItem(item, index)`** - Añadir un nuevo artículo al rollo (opcionalmente en el índice específico)
- **`removeItem(index)`** - Eliminar el artículo en el índice
- **`getCurrentIndex()`** - Obtenga el índice de elementos activos actuales
- **`getTotalItems()`** - Obtenga el número total de artículos

<a id="playback-control"></a>
#### Control de reproducción

- **`play()`** - Empieza el juego automático .
- **`pause()`** - Pausa de reproducción automática
- **`isPlaying()`** - Compruebe si la reproducción automática está activa

<a id="event-system"></a>
#### Sistema de eventos

- **`on(event, callback)`** - Suscribirse al evento
- **`off(event, callback)`** - Desinscripción del evento
- **`getConfig()`** - Obtenga la configuración actual

<a id="lifecycle"></a>
#### Ciclo de vida

- **`destroy()`** - Cancelar el trabajo pendiente, pausar los vídeos administrados, eliminar los manipuladores y restaurar los nodos DOM originales y los atributos de propiedad
- **`SWR.getInstance(selector)`** - Obtenga una instancia existente o `null`
- **`SWR.initAll(root?)`** - Inicializa los elementos `[data-swr]` en un documento o subárbol y devuelve sus instancias

<a id="events"></a>
### Los acontecimientos

- **`initialized`** - Emitido en una micro tarea después de la inicialización; suscribirse inmediatamente después de la construcción
- **`navigationChanged`** - Emitido cuando el elemento activo cambia
- **`slideStarted`** - Emitido cuando se inicia la animación de diapositivas
- **`slideCompleted`** - Emitido cuando se completa la animación de diapositivas
- **`autoplayStart`** - Emitido cuando se inicia la reproducción automática
- **`autoplayPause`** - Emitido cuando se detiene la reproducción automática
- **`autoplayTick`** - Emitido en cada marca de intervalo de reproducción automática
- **`autoplayPausedTemporarily`** - Emitido cuando la reproducción automática se detiene temporalmente
- **`swipeDetected`** - Emitido cuando se detecta un deslizamiento
- **`tapDetected`** - Emitido cuando se detecta el toque (reproducción automática de los conjuntos)
- **`keyboardEvent`** - Emitido en la interacción del teclado
- **`wheelDetected`** - Emitido cuando se utiliza la rueda del ratón
- **`dragDetected`** - Emitido cuando se detecta arrastre del ratón
- **`beforeRender`** - Emitido antes de que el artículo se presente
- **`afterRender`** - Emitido después de renderizar el artículo
- **`itemAdded`** - Emitido cuando se añade el artículo
- **`itemRemoved`** - Emitido cuando se elimina el artículo
- **`itemUpdated`** - Emitido cuando se actualiza el artículo
- **`itemsCleared`** - Emitido cuando todos los artículos se eliminen
- **`mediaPlaybackError`** - Emitido con `{ index, error }` cuando se rechaza la reproducción automática de vídeo activo
- **`destroy`** - Emitido una vez después de la limpieza, antes de que se eliminen las suscripciones

<a id="item-object-structure"></a>
### Artículo estructura de objeto

<a id="video-item"></a>
#### Artículo del vídeo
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
#### Artículo de la imagen
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### Artículo HTML
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## Iniciación y ciclo de vida

El UMD/CDN construir inicializa `[data-swr]` Marcado en DOM listo. Las importaciones nativas del MES no tienen inicialización automática de DOM ni asignaciones globales; `new SWR(...)` o `SWR.initAll(document)` Es decir, explícitamente. Las importaciones son seguras durante la representación del servidor, pero construir una instancia requiere un DOM del navegador.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

La prioridad de configuración es por defecto → opciones JavaScript → atributos de datos. Las diapositivas DOM existentes tienen prioridad sobre las `items` configuradas. La construcción duplicada devuelve la instancia existente y no aplica nuevas opciones. Destruya la instancia antes de reconfigurarla. El marcado recién insertado se inicia con otra llamada explícita `SWR.initAll(subtree)`.

La navegación durante una transición activa se ignora antes de los cambios de estado. El elemento insertion/removal resuelve la transición, actualiza los nodos DOM reales y conserva el elemento activo cuando sea posible. La eliminación de la partida activa selecciona la siguiente o la anterior al final. Los índices navigation/removal inválidos no hacen nada; se añaden posiciones de inserción inválidas. Los rollos vacíos y de diapositivas únicas no se ejecutan automáticamente.

<a id="video-playback-and-trusted-html"></a>
## La reproducción de videos y el HTML confiable

Reproducción automática de diapositivas (`play()`/`pause()`) es separado de cada elemento de vídeo `autoplay` Opción. SWR reproduce un vídeo automáticamente solo cuando su diapositiva está activa y ese video solicita reproducción automática. Se detiene los vídeos ocultos y suspende la reproducción automática cuando el documento o rollo está oculto. Un rechazo `video.play()` emisiones `mediaPlaybackError`Nunca se convierte en un rechazo de la promesa sin manejar. Utilice vídeo en línea silenciado para la reproducción automática móvil, y mantenga los controles nativos disponibles cuando la reproducción requiera interacción del usuario.

HTML personalizado `content` se inserta como marcado de confianza. **SWR no desinfecta el HTML.** Desinfectar el contenido generado por el usuario o externo antes de pasarlo a SWR. Las diapositivas DOM conservan sus nodos originales y los oyentes de aplicaciones.

El gesto se inicia en enlaces, formularios, contenido editable, controles de medios nativos, o `[data-swr-ignore]` están reservados para esos controles. Establezca el `controls: false` de un elemento de vídeo cuando toda su superficie de video acepte gestos de rollo. Se permite el zoom de pincha. Los clics derivados del tacto se deduplican. Los atajos de teclado se dirigen al rollo enfocado, con el retroceso hover fuera de otro rollo; los objetivos editable/control retienen sus llaves.

<a id="seamless-infinite-scrolling"></a>
## Descargar sin interrupciones

SWR cuenta con una animación inteligente que crea una experiencia de desplazamiento natural y continua similar a Instagram Reels:

- **Dirección natural**: Al deslizar hacia arriba el último elemento, continúa suavemente hacia arriba hasta el primer elemento (sin saltar hacia abajo)
- **Intuitive Flow**: Al deslizar hacia abajo el primer elemento, continúa sin problemas hacia abajo hasta el último elemento
- **Loop automático**Cuando: `autoplay: true` se fija, `loop` se habilitó automáticamente para reproducción continua
- **Seamless Transitions**: utiliza transformaciones CSS optimizadas para animaciones suaves y aceleradas por GPU

<a id="how-it-works"></a>
### Cómo funciona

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
## Ejemplos

<a id="example-1-basic-setup-with-autoplay"></a>
### Ejemplo 1: Configuración básica con juego automático

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### Ejemplo 2: Control manual de bucle

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### Ejemplo 3: Manejo de eventos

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
### Ejemplo 4: Gestión dinámica de contenidos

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
### Ejemplo 5: Configuración completa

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
### Ejemplo 6: Estilo personalizado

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
## Control de navegación

<a id="keyboard"></a>
### El teclado
- **Arrow Down** / **Flecha derecha** - Siguiente artículo
- **Arrojar hacia arriba** / **La flecha a la izquierda** - Artículo anterior
- **Z Espacio** - Descarga automática

### Touch/Mouse
- **Desliza hacia arriba** / **Arraste hacia arriba** - Siguiente artículo
- **Desplace hacia abajo** / **Arrastrar hacia abajo** - Artículo anterior
- **Tap/Click** - Descargar la reproducción automática
- **Mouse Wheel Up** - artículo anterior
- **Mouse Wheel Down** - Próximo artículo

<a id="responsive-behavior"></a>
## Comportamiento reactivo

El rollo se escala a su ancho de contenedor y mantiene un **9:16** proporción de aspecto por defecto tanto en móviles como en escritorios. Configuración `aspectRatio` (por ejemplo, `16:9` o `1:1`) para elegir otra proporción fija. El cambio automático de ratio basado en puntos de ruptura no forma parte de la v1.

<a id="important-behaviors"></a>
## Comportamientos importantes

<a id="autoplay-and-loop"></a>
### Juego automático y circuito
- ¿Cuándo? `autoplay: true` se fija, `loop` se ha activado automáticamente (a menos que se establezca explícitamente en `false`)
- Esto garantiza una reproducción continua sin detenerse en el último punto
- Para desactivar el circuito automático, establece explícitamente `loop: false` en su configuración

<a id="seamless-wrap-animation"></a>
### Animación de envoltura sin costuras
- Cuando `loop: true`, navegar desde el último elemento hasta el primero (o viceversa) utiliza una animación sin fisuras
- La dirección de la animación coincide con el gesto del usuario para una experiencia intuitiva
- Deslizar hacia arriba en el último elemento → continúa hacia arriba al primer elemento
- Deslizar hacia abajo en el primer punto → continúa hacia abajo hasta el último punto

<a id="interaction-pausing"></a>
### Pausa de interacción
- Cuando `enableAutoplayPauseOnInteraction: true`, las interacciones del usuario (swipe, toque, teclado, rueda, arrastre) interrumpen temporalmente la reproducción automática
- La reproducción automática se reanuda después de milisegundos `autoplayResumeDelay`
- Tap/click en el interruptor de superficie de rodillo no interactivo reproducción automática on/off
- Explicito `pause()` cancela la reanudación temporal; automática de reproducción sin bucle se detiene en la última diapositiva
- Suspensión de visibilidad reanuda sólo la reproducción que se solicitó antes de la suspensión

<a id="accessibility"></a>
## Accesividad

- Soporte de navegación en teclado (tasas de flecha)
- Las etiquetas de las regiones y los diapositivos; indicar un `aria-label` o `aria-labelledby` en cada rodillo
- Las diapositivas inactivas utilizan `inert` y `aria-hidden`; el foco se mueve al rodillo cuando su control activo desaparece
- La navegación manual se anuncia a través de una región en vivo educada
- Los enlaces nativos, los formularios, el contenido editable y los controles de vídeo retienen el manejo de entradas
- Estilos de alto contraste y transiciones inmediatas bajo `prefers-reduced-motion`

<a id="browser-support"></a>
## Soporte para el navegador

- Chrome/Edge (más reciente)
- Firefox (más reciente)
- Safari (último)
- Los navegadores móviles (iOS Safari, Chrome Mobile)

<a id="license"></a>
## Licencia

Licencia del MIT

<a id="contributing"></a>
## Contribución

¡Las contribuciones son bienvenidas! Por favor, siéntase libre de enviar preguntas y retirar solicitudes.
