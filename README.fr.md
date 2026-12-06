# SenangWebs Roll (SWR)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

Une bibliothèque de rouleaux léger et réactif pour créer des rouleaux multimédias mobiles similaires à Instagram Reels ou YouTube Shorts.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

![SenangWebs Roll Preview](https://raw.githubusercontent.com/a-hakim/senangwebs-roll/master/swr_preview.png)

<a id="features"></a>
## Caractéristiques

- **Multiple types de médias**: Support pour les images, vidéos et contenu HTML personnalisé
- **Two méthodes d'initialisation**: attributs de données HTML ou API JavaScript
- **Touch & Keyboard Navigation**: gestes de balayage et prise en charge des flèches
- **Seamless Scrolling Infinite**: animation enveloppée naturelle lors de la boucle (comme Instagram Reels)
- **Smart Autoplay**: Active automatiquement la mise en boucle pour une lecture continue
- **Support pour le glisser-déposer et la roue de la souris**: navigation complète sur le bureau avec glisser-deposer et roulement de la souse
- **Customizable**: Configuration flexible pour les rapports d'aspect, le jeu automatique, la boucle et plus encore
- **Lightweight & Responsive**: Optimisé pour les appareils mobiles et de bureau
- **No Dependances**: JavaScript à la vanille pure, aucune bibliothèque externe n'est requise
- **Event System**: événements personnalisés pour un contrôle complet du comportement de roulement
- **Accessibilité**: diapositives étiquetées, inertie de diapositifs inactifs, navigation sur le clavier et support de mouvement réduit

<a id="quick-start"></a>
## Un début rapide

### Installation

Installation à partir de npm:

```bash
npm install senangwebs-roll
```

Le paquet comprend des déclarations TypeScript pour sa configuration, les types d'éléments et les méthodes publiques.

Pour CommonJS, l'exportation existante de constructeurs reste disponible: `const SWR = require('senangwebs-roll')`.

Ou inclure les fichiers CSS et JS compilés directement dans votre HTML:

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.css">
<script src="https://unpkg.com/senangwebs-roll@1.1.0/dist/swr.min.js"></script>
```

Pour un projet TypeScript ou un projet JavaScript bundled:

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
### Météo 1: API JavaScript (recommandé)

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
### Méthode 2: Attributs de données HTML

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
## Options de configuration

| Option | Type | Par défaut | Définition |
|--------|------|---------|-------------|
| `aspectRatio` | string | `'9:16'` | Le rapport d'aspect du rouleau (p. ex., "9:16", "16:9", "1:1") |
| `loop` | boolean | `false` | Activer une boucle infinie à travers les éléments (auto-activée lorsque `autoplay` est vrai) |
| `autoplay` | boolean | `false` | Démarrer la lecture automatique sur charge (activation automatique) `loop` si elle n'est pas explicitement définie) |
| `autoplayInterval` | number | `5000` | Temps entre les diapositives de lecture automatique (millisecondes) |
| `enableKeyboard` | boolean | `true` | Activer la navigation à clé flèche |
| `enableTouch` | boolean | `true` | Activer la navigation par gestes |
| `enableWheel` | boolean | `true` | Activer la navigation à roue de souris |
| `enableMouseDrag` | boolean | `true` | Activer la navigation par glisser la souris |
| `enableAutoplayPauseOnInteraction` | boolean | `true` | Arrêter la lecture automatique de l'interaction utilisateur |
| `autoplayResumeDelay` | number | `3000` | Retard avant de reprendre la lecture automatique (millisecondes) |
| `transitionDuration` | number | `350` | Durée d'animation des diapositives (millisecondes) |
| `swipeThreshold` | number | `50` | Distance minimale de balayage pour déclencher la navigation (pixels) |

<a id="data-attribute-configuration"></a>
### Configuration des attributs de données

Utilisez les attributs de données HTML pour la configuration:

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
## Référence de l'API

<a id="methods"></a>
### Les méthodes

<a id="navigation"></a>
#### La navigation

- **`next()`** - Naviguez vers le prochain article
- **`prev()`** - Naviguer vers l' article précédent
- **`goTo(index)`** - Saut à l'indice de la composition spécifique

<a id="item-management"></a>
#### Gestion des articles

- **`addItem(item, index)`** - Ajout d'un nouvel article au rouleau (optionnellement à l'indice spécifique)
- **`removeItem(index)`** - Supprimer l'article à l'index
- **`getCurrentIndex()`** - Obtenez l'indice des éléments actifs actuels
- **`getTotalItems()`** - Obtenez le nombre total d'articles

<a id="playback-control"></a>
#### Contrôle de lecture

- **`play()`** - Début de la lecture automatique
- **`pause()`** - Arrêt de lecture automatique
- **`isPlaying()`** - Vérifiez si le jeu automatique est actif

<a id="event-system"></a>
#### Système d'événements

- **`on(event, callback)`** - Abonnez-vous à l'événement
- **`off(event, callback)`** - Désabonnement à l'événement
- **`getConfig()`** - Obtenez la configuration actuelle

<a id="lifecycle"></a>
#### Cycle de vie

- **`destroy()`** - Annuler le travail en attente, pauser les vidéos gérées, supprimer les manipulateurs et restaurer les nœuds DOM originaux et les attributs appartenant
- **`SWR.getInstance(selector)`** - Obtenez une instance existante ou `null`
- **`SWR.initAll(root?)`** - Initialisez les éléments `[data-swr]` dans un document ou un sous-arbre et renvoyez leurs instances

<a id="events"></a>
### Les événements

- **`initialized`** - Émis dans une micro-tasque après initialisation; souscrit immédiatement après construction
- **`navigationChanged`** - Émis lors des modifications de l'élément actif
- **`slideStarted`** - Émis lors du démarrage de l'animation des diapositives
- **`slideCompleted`** - Émis à l'issue de l'animation des diapositives
- **`autoplayStart`** - Émis lors du démarrage de la lecture automatique
- **`autoplayPause`** - Émis lors de pauses de lecture automatique
- **`autoplayTick`** - Émis à chaque détection de l'intervalle de lecture automatique
- **`autoplayPausedTemporarily`** - Émis lors de pauses temporaires de lecture automatique
- **`swipeDetected`** - Émis lors de la détection du balayage
- **`tapDetected`** - Émis lors de la détection du tap (jouée automatiquement par les connecteurs)
- **`keyboardEvent`** - Émis sur l'interaction du clavier
- **`wheelDetected`** - Émis lors de l'utilisation d'une roue de souris
- **`dragDetected`** - Émis lors de la détection du glissement de la souris
- **`beforeRender`** - Émis avant le rendu de l'article
- **`afterRender`** - Émis après les rendements des éléments
- **`itemAdded`** - Émis lors de l'ajout d'un élément
- **`itemRemoved`** - Émis lors de la suppression de l'article
- **`itemUpdated`** - Émis lors de la mise à jour du poste
- **`itemsCleared`** - Émis lorsque tous les articles sont dédoublés
- **`mediaPlaybackError`** - Émis avec `{ index, error }` lorsque la lecture automatique vidéo active est rejetée
- **`destroy`** - Émis une fois après le nettoyage, avant l'élimination des abonnements

<a id="item-object-structure"></a>
### Article Structure de l'objet

<a id="video-item"></a>
#### Article vidéo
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
#### Article de l'image
```javascript
{
    type: 'image',
    src: 'path/to/image.jpg',
    alt: 'Image description',
    title: 'Image title'
}
```

<a id="html-item"></a>
#### Article HTML
```javascript
{
    type: 'html',
    content: '<div>HTML content</div>'
}
```

<a id="initialization-and-lifecycle"></a>
## Initialisation et cycle de vie

Les UMD/CDN construire initiales `[data-swr]` Marqueur sur DOM prêt. Les importations nationales du MES n'ont pas d'initialisation automatique de DOM ni de désignation globale; `new SWR(...)` ou `SWR.initAll(document)` explicitement. Les importations sont sécurisées pendant le rendu du serveur, mais construire une instance nécessite un navigateur DOM.

```javascript
import SWR from 'senangwebs-roll';
import 'senangwebs-roll/dist/swr.css';

const instances = SWR.initAll(document);
const roll = SWR.getInstance('#myRoll');
```

La priorité de configuration est les défauts → options JavaScript → attributs de données. Les diapositives DOM existants ont la priorité sur les `items` configurés. La construction dupliquée renvoie l'instance existante et n'applique pas de nouvelles options. Détruisez l'instance avant de la reconfigurer. Le marquage nouvellement inséré est initialisé par un autre appel explicite `SWR.initAll(subtree)`.

La navigation pendant une transition active est ignorée avant les changements d'état. L'élément insertion/removal régle la transition, met à jour les nœuds DOM réels et préserve l'élément actif lorsque cela est possible. En supprimant l'élément actif, on sélectionne le poste suivant ou le poste précédent à la fin. Les indices invalides navigation/removal ne font rien; les positions d'insertion invalides sont ajoutées. Les rouleaux vides et à diapositive unique ne fonctionnent pas automatiquement.

<a id="video-playback-and-trusted-html"></a>
## La lecture de vidéos et le HTML fiable

Le jeu automatique des diapositives (`play()`/`pause()`) est séparé des articles de chaque vidéo `autoplay` Une option. SWR ne reproduit automatiquement une vidéo que lorsque sa diapositive est active et que la vidéo demande la lecture automatique. Il arrête les vidéos cachées et suspend la lecture automatique lorsque le document ou le rouleau est caché. Un rejeté `video.play()` émissions `mediaPlaybackError`Il ne devient jamais un rejet de promesse. Utilisez des vidéos en ligne silencieuses pour la lecture automatique mobile et gardez les commandes natives disponibles lorsque la lecture peut nécessiter une interaction avec l'utilisateur.

HTML personnalisé `content` est inséré comme marquage fiable. **SWR ne désinfecte pas le HTML.** Désinfecter le contenu généré par l'utilisateur ou externe avant de le transférer à SWR. Les diapositives DOM conservent leurs nœuds d'origine et les auditeurs de l'application.

Les gestes commencent sur les liens, les formulaires, le contenu éditable, les contrôles de médias natifs ou `[data-swr-ignore]` sont réservés à ces contrôles. Définir le `controls: false` d'un élément vidéo lorsque toute sa surface vidéo doit accepter des gestes de roulement. Le zoom est autorisé. Les clics dérivés du toucher sont déduplicés. Les raccourcis de clavier ciblent le rouleau concentré, avec l'arrière-plan flottant à l'extérieur d'un autre rouleau; les cibles editable/control conservent leurs clés.

<a id="seamless-infinite-scrolling"></a>
## Le défilement sans fin

SWR dispose d'une animation intelligente qui crée une expérience de défilement naturelle et continue similaire à Instagram Reels:

- ** Direction naturelle**: En faisant glisser le dernier élément vers le haut, il se poursuit doucement vers le haut jusqu'au premier élément (pas de saut en descente)
- **Intuitive Flow**: En faisant glisser vers le bas le premier élément, il continue sans heurts vers le bas jusqu'au dernier élément
- **Loup automatique**Lorsque: `autoplay: true` est réglée, `loop` est activé automatiquement pour la lecture continue
- **Transitions sans fil**: utilise des transformations CSS optimisées pour des animations lisses et accélérées par GPU

<a id="how-it-works"></a>
### Comment cela fonctionne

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
## Exemples

<a id="example-1-basic-setup-with-autoplay"></a>
### Exemple 1: Configuration de base avec lecture automatique

```javascript
const roll = new SWR('#roll', {
    autoplay: true,  // Loop is auto-enabled
    autoplayInterval: 3000
});
```

<a id="example-2-manual-loop-control"></a>
### Exemple 2: Contrôle manuel de la boucle

```javascript
// Disable automatic loop enabling (if you want autoplay to stop at the end)
const roll = new SWR('#roll', {
    autoplay: true,
    loop: false,  // Explicitly set to false to override auto-enabling
    autoplayInterval: 3000
});
```

<a id="example-3-event-handling"></a>
### Exemple 3: Gestion des événements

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
### Exemple 4: Gestion dynamique du contenu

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
### Exemple 5: Configuration complète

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
### Exemple 6: Style personnalisé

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
## Contrôles de navigation

<a id="keyboard"></a>
### Le clavier
- **La flèche vers le bas** / **La flèche à droite** - Le prochain article
- **La flèche en haut** / **Arrow à gauche** - Article précédent
- **Espace** - Joue automatique de la téléphonie

### Touch/Mouse
- **Faites glisser vers le haut** / **Tirez-le en haut** - Le prochain article
- **Faites glisser vers le bas** / **Tirez vers le bas** - Article précédent
- **Tap/Click**
- **Voule de souris Up** - Article précédent
- **La roue de la souris vers le bas** - Article suivant

<a id="responsive-behavior"></a>
## Un comportement réactif

Le rouleau s'élève à la largeur de son conteneur et maintient un **9:16** le rapport d'aspect par défaut sur les appareils mobiles et de bureau. Configuration `aspectRatio` (par exemple, `16:9` ou `1:1`) pour choisir un autre ratio fixe. La commutation automatique des rapports basée sur les points de rupture ne fait pas partie de v1.

<a id="important-behaviors"></a>
## Des comportements importants

<a id="autoplay-and-loop"></a>
### Autoplay et boucle
- Quand ? `autoplay: true` est réglée, `loop` est activé automatiquement (sauf spécification explicite de `false`)
- Cela assure une lecture continue sans s'arrêter au dernier élément
- Pour désactiver le loop automatique, définissez explicitement `loop: false` dans votre configuration

<a id="seamless-wrap-animation"></a>
### Animation en carton sans couture
- Lorsque `loop: true`, pour naviguer du dernier élément au premier (ou vice versa) utilise une animation transparente
- La direction de l'animation correspond au geste de l'utilisateur pour une expérience intuitive
- Faites glisser vers le haut sur le dernier point → continue vers le haut jusqu' au premier point
- Faites glisser vers le bas sur le premier article → continue vers le bas jusqu' au dernier article

<a id="interaction-pausing"></a>
### Arrêt de l'interaction
- Lorsque `enableAutoplayPauseOnInteraction: true`, les interactions de l'utilisateur (swipe, tap, clavier, roue, glisser) interrompt temporairement la lecture automatique
- La lecture automatique reprend après `autoplayResumeDelay` millisecondes
- Tap/click sur le rouleau non interactif sur la surface des interrupteurs de lecture automatique on/off
- `pause()` annule temporairement la reprise; la lecture automatique sans boucle s'arrête à la dernière diapositive
- La suspension de la visibilité ne reprend que la lecture demandée avant la suspension

<a id="accessibility"></a>
## L'accessibilité

- Support de navigation sur le clavier (cliques à flèche)
- Les étiquettes de la région et des diapositives; indiquer un `aria-label` ou `aria-labelledby` sur chaque rouleau
- Les diapositives inactives utilisent `inert` et `aria-hidden`; le focus se déplace vers le rouleau lorsque son contrôle actif disparaît
- La navigation manuelle est annoncée à travers une zone de vie poli
- Les liens natifs, les formulaires, le contenu éditable et les contrôles vidéo conservent la manipulation des entrées
- Des styles de haut contraste et des transitions immédiates sous `prefers-reduced-motion`

<a id="browser-support"></a>
## Soutien au navigateur

- Chrome/Edge (dernière)
- Firefox (le dernier)
- Safari (dernière)
- Les navigateurs mobiles (iOS Safari, Chrome Mobile)

<a id="license"></a>
## La licence

Licence MIT

<a id="contributing"></a>
## Contribution

Les contributions sont les bienvenues ! S'il vous plaît, n'hésitez pas à soumettre des questions et à retirer les demandes.
