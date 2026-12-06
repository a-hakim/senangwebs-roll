# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

Uma biblioteca de rolos leve e responsiva para criar rolos de mídia semelhantes a móveis, como Instagram Reels ou YouTube Shorts.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## Características

- **Multiple Media Types**: Suporte para imagens, vídeos e conteúdo HTML personalizado
- **Two Metodos de inicialização**: atributos de dados HTML ou API JavaScript
- **Touch & Keyboard Navigation**: Gestos de deslizar e suporte à chave de flecha
- **Seamless Infinite Scrolling**: Animação natural envolvente ao loopar (como Instagram Reels)
- **Smart Autoplay**: Abilita automaticamente o loop para reprodução contínua
- **Mouse Drag & Wheel Support**: Navegação completa de desktop com arrasto do mouse e rolagem da roda
- **Customizable**: Configuração flexível para proporções de aspecto, reprodução automática, looping e muito mais
- **Lightweight & Responsive**: Otimizado para dispositivos móveis e desktop
- **No Dependências**: JavaScript de baunilha pura, não são necessárias bibliotecas externas
- **Event System**: Eventos personalizados para controle completo do comportamento de rolamento
- **Accessibilidade**: Slides rotulados, inercia de slide inativa, navegação no teclado e suporte de movimento reduzido

<a id="quick-start"></a>
## Começo rápido

<a id="installation"></a>
### Instalação

Instalação a partir de npm:

```bash
npm install senangwebs-roll
```

O pacote inclui declarações do TypeScript para sua configuração, tipos de itens e métodos públicos.

Para o CommonJS, a exportação existente de constructores continua disponível: `const SWR = require('senangwebs-roll')`.

Ou inclua os arquivos CSS e JS compilados diretamente no seu HTML:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

Para um projeto TypeScript ou JavaScript em conjunto:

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
### Método 1: API JavaScript (Recomendado)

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
### Método 2: Atributos de dados HTML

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
## Opções de configuração

| Opção | Tipo | Default | Descrição |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | Relação de aspecto do rolo (por exemplo, "9:16", "16:9", "1:1") |
| `loop` | boolean | `false` | Habilitar o loop infinito através de itens (automaticamente habilitado quando `autoplay` é verdade) |
| `autoplay` | boolean | `false` | Iniciar a reprodução automática automaticamente na carga (automaticamente habilita `loop` se não for especificado explícitamente) |
| `autoplayInterval` | number | `5000` | Tempo entre os slides de reprodução automática (milissegundos) |
| `enableKeyboard` | boolean | `true` | Habilitar a navegação com chave de flecha |
| `enableTouch` | boolean | `true` | Habilitar a navegação de gesto de deslizar |
| `enableWheel` | boolean | `true` | Habilitar a navegação da roda do mouse |
| `enableMouseDrag` | boolean | `true` | Habilitar a navegação de arrasto do mouse |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | Pausa de reprodução automática na interação do usuário |
| `autoplayResumeDelay` | number | `3000` | Retardo antes de reiniciar a reprodução automática (milissegundos) |
| `transitionDuration` | number | `350` | Duração da animação para slides (milissegundos) |
| `swipeThreshold` | number | `50` | Distância mínima de deslizar para desencadear a navegação (pixels) |

<a id="data-attribute-configuration"></a>
### Configuração de atributo de dados

Use atributos de dados HTML para configuração:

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
## Referência de API

<a id="methods"></a>
### Métodos

<a id="navigation"></a>
#### Navegação

- **`next()`** - Navegação para o próximo item
- **`prev()`** - Navegação para item anterior
- **`goTo(index)`** - Salto para o índice de itens específicos

<a id="item-management"></a>
#### Gestão de itens

- **`addItem(item, index)`** - Adicionar um novo item ao rolo (opcionalmente em índice específico)
- **`removeItem(index)`** - Remover item no índice
- **`getCurrentIndex()`** - Obter o índice de itens ativos atuais
- **`getTotalItems()`** - Obter o número total de itens

<a id="playback-control"></a>
#### Controle de reprodução

- **`play()`** - Começa a jogar automaticamente .
- **`pause()`** - Pausa de reprodução automática
- **`isPlaying()`** - Verifique se a reprodução automática está ativa

<a id="event-system"></a>
#### Sistema de Eventos

- **`on(event, callback)`** - Subscreva-se ao evento
- **`off(event, callback)`** - Desinscrever-se do evento
- **`getConfig()`** - Obter a configuração atual

<a id="lifecycle"></a>
#### Ciclo de vida

- **`destroy()`** - Cancelar trabalhos pendentes, pausar vídeos gerenciados, remover manipuladores e restaurar os nós DOM originais e atributos de propriedade
- **`SWR.getInstance(selector)`** - Obter uma instância existente ou `null`
- **`SWR.initAll(root?)`** - Iniciar os elementos `[data-swr]` em um documento ou subárvore e devolver suas instâncias

<a id="events"></a>
### Eventos

- **`initialized`** - Emite-se numa microtarefa após a inicialização; subscreva imediatamente após a construção
- **`navigationChanged`** - Emite-se quando o item ativo muda
- **`slideStarted`** - Emitido quando a animação de slides começa
- **`slideCompleted`** - Emitido quando a animação de diapositivos estiver concluída
- **`autoplayStart`** - Emitido ao iniciar a reprodução automática
- **`autoplayPause`** - Emitido quando a reprodução automática faz pausas
- **`autoplayTick`** - emitido em cada marca de intervalo de reprodução automática
- **`autoplayPausedTemporarily`** - Emitiu quando a reprodução automática faz pausas temporárias
- **`swipeDetected`** - Emitido quando é detectado o deslizamento
- **`tapDetected`** - Emitido quando é detectado o toque (reprodução automática de conjuntos)
- **`keyboardEvent`** - emitido na interação do teclado
- **`wheelDetected`** - Emitido quando se usa uma roda de mouse
- **`dragDetected`** - Emitido quando é detectado o arrasto do mouse
- **`beforeRender`** - Emite-se antes da apresentação do item
- **`afterRender`** - Emitido após o renderização do item
- **`itemAdded`** - Emite-se ao adicionar o item
- **`itemRemoved`** - Emitido quando o item é retirado
- **`itemUpdated`** - Emitido quando o item é atualizado
- **`itemsCleared`** - Emite-se quando todos os itens forem autorizados
- **`mediaPlaybackError`** - Emitido com o `{ index, error }` quando a reprodução automática de vídeo ativo é rejeitada
- **`destroy`** - Emite-se uma vez após a limpeza, antes da liquidação das assinaturas

<a id="item-object-structure"></a>
### Objeto Estrutura

<a id="video-item"></a>
#### Item de vídeo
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
#### Item de imagem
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
## Inicialização e ciclo de vida

O UMD/CDN construção inicializa `[data-swr]` Marcação em DOM pronta. As importações nativas do MES não têm inicialização automática de DOM ou atribuições globais; `new SWR(...)` ou `SWR.initAll(document)` Explicitamente. As importações são seguras durante a renderização do servidor, mas construir uma instância requer um navegador DOM.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

A prioridade de configuração é padrão → opções JavaScript → atributos de dados. Os slides DOM existentes têm prioridade sobre os `items` configurados. A construção duplicada retorna a instância existente e não aplica novas opções. Destruir a instância antes de reconfigurá-la. A marcação recém inserida é iniciada por outra chamada explícita `SWR.initAll(subtree)`.

A navegação durante uma transição ativa é ignorada antes das mudanças de estado. O item insertion/removal resolve a transição, atualiza os nós DOM reais e preserva o item ativo quando possível. A eliminação da parte ativa seleciona a seguinte ou a parte anterior no final. Os índices inválidos navigation/removal não funcionam; apêndice as posições de inserção inválidas. Os rolos vazios e de diapositivas simples não executam a reprodução automática de diapositiva.

<a id="video-playback-and-trusted-html"></a>
## Reprodução de vídeos e HTML confiável

Reprodução automática de diapositivos (`play()`/`pause()`) é separado dos artigos de cada vídeo `autoplay` Opção. SWR Reproduz automaticamente um vídeo apenas quando o slide estiver ativo e esse vídeo solicitar a reprodução automática. Pára os vídeos ocultos e suspende a reprodução automática quando o documento ou rolo está escondido. Um rejeitado `video.play()` emissões `mediaPlaybackError`Nunca se torna uma promessa de rejeição. Use vídeo em linha silenciado para reprodução automática móvel e mantenha os controles nativos disponíveis quando a reprodução possa exigir interação do usuário.

HTML personalizado `content` é inserido como marcação de confiança. **SWR não desinfecta o HTML.** Desinfectar conteúdo gerado pelo usuário ou externo antes de passá-lo para SWR. Os slides DOM mantêm os nós originais e os ouvintes de aplicativos.

Gestura começa em links, formulários, conteúdo editável, controles nativos de mídia, ou `[data-swr-ignore]` são reservados para esses controles. Estabeleça o `controls: false` de um item de vídeo quando toda a sua superfície de vídeo deve aceitar gestos de rolamento. O zoom é permitido. Os cliques de toque são deduplicados. Os atalhos do teclado visam o rolo focado, com a queda de volta fora de outro rolo; os alvos editable/control mantêm suas chaves.

<a id="seamless-infinite-scrolling"></a>
## Rolamento sem interrupção infinita

O SWR possui animação envolvente inteligente que cria uma experiência de rolagem natural e contínua semelhante ao Instagram Reels:

- ** Direcção natural**: Ao deslizar o último item para cima, ele continua suavemente para cima até ao primeiro item (sem saltar para baixo)
- **Intuitivo Flow**: Ao deslizar para baixo no primeiro item, continua suavemente para baixo até ao último item
- **A Automático Loop**: Quando o `autoplay: true` estiver configurado, o `loop` é ativado automaticamente para reprodução contínua
- **Seamless Transitions**: utiliza transformações CSS otimizadas para animações suaves e aceleradas por GPU

<a id="how-it-works"></a>
### Como funciona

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
## Exemplos

<a id="example-1-basic-setup-with-autoplay"></a>
### Exemplo 1: Configuração básica com reprodução automática

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### Exemplo 2: Controle manual do circuito

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### Exemplo 3: Tratamento de Eventos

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
### Exemplo 4: Gerenciamento dinâmico de conteúdo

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
### Exemplo 5: Configuração completa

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
### Exemplo 6: Estilo personalizado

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
## Controles de navegação

<a id="keyboard"></a>
### Quadros de teclado
- **Arco para baixo** / **Flecha à direita** - Próximo item
- **Arrow Up** / **Flecha à esquerda** - Artigo anterior
- **Space** - Descarga automática

### Touch/Mouse
- **Deslizar para cima** / **Arraste para cima** - Próximo item
- **Deslizar para baixo** / **Arraste para baixo** - Artigo anterior
- **Tap/Click** - Desligação automática
- ** Mouse Wheel Up** - Artigo anterior
- **Z Mouse Wheel Down** - Próximo artigo

<a id="responsive-behavior"></a>
## Comportamento de resposta

A balança do rolo para a largura do recipiente e mantém um **9:16** Proporção de aspecto por defeito tanto para dispositivos móveis como para computadores de mesa. Configuração `aspectRatio` (por exemplo, `16:9` ou `1:1`) para escolher outro índice fixo. A comutação automática de relação baseada em ponto de ruptura não faz parte do v1.

<a id="important-behaviors"></a>
## Comportamentos importantes

<a id="autoplay-and-loop"></a>
### Autoplay e Loop
- Quando o `autoplay: true` é definido, o `loop` está ativado automaticamente (a menos que seja explicitamente definido como `false`)
- Isto garante uma reprodução contínua sem parar no último item
- Para desativar o circuito automático, definir explicitamente `loop: false` na sua configuração

<a id="seamless-wrap-animation"></a>
### Animação de revestimento sem costura
- Quando o `loop: true`, navegando do último item para o primeiro (ou vice-versa) usa uma animação perfeita
- A direção da animação corresponde ao gesto do usuário para uma experiência intuitiva
- Deslizar para cima no último item → continua para cima para o primeiro item
- Deslizar para baixo no primeiro item → continua para baixo para o último item

<a id="interaction-pausing"></a>
### Pausa de Interação
- Quando o `enableAutoplayPauseOnInteraction: true`, as interações do usuário (swipe, tap, teclado, roda, arrastar) pausam temporariamente a reprodução automática
- A reprodução automática retoma após milissegundos `autoplayResumeDelay`
- Tap/click na superfície de rolamento não interativa, as alternadoras são reproduzidas automaticamente on/off
- Explicito `pause()` cancelar a reinicialização temporária; não-looping auto reprodução para no último slide
- A suspensão de visibilidade retoma apenas a reprodução solicitada antes da suspensão

<a id="accessibility"></a>
## Accessibilidade

- Suporte de navegação no teclado (chaves de flecha)
- Relíquias de região e diapositivas; indicar um `aria-label` ou `aria-labelledby` em cada rolo
- Os slides inativos usam `inert` e `aria-hidden`; o foco muda para o rolo quando o controle ativo desaparece
- A navegação manual é anunciada através de uma região viva educada
- Links nativos, formulários, conteúdo editável e controles de vídeo mantêm a manipulação de entrada
- Estilos de alto contraste e transições imediatas sob o `prefers-reduced-motion`

<a id="browser-support"></a>
## Suporte de navegador

- Chrome/Edge (última)
- Firefox (última)
- Safari (última)
- Browsers móveis (iOS Safari, Chrome Mobile)

<a id="license"></a>
## Licença

Licença MIT

<a id="contributing"></a>
## Contribuição

As contribuições são bem-vindas! Sentem-se à vontade para enviar questões e retirar pedidos.
