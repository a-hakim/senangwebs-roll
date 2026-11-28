---
name: senangwebs-roll
description: Mobile-style vertical media roll (Reels/Shorts-like) for images, videos, and HTML with touch, keyboard, and mouse navigation.
version: 1.1.0
package: senangwebs-roll
---

# SenangWebs Roll (SWR)

## Quick Reference

- **Purpose**: Instagram Reels / YouTube Shorts style vertical media scroller
- **Entry**: `src/swr.js` (UMD) and `src/swr.esm.js` (ESM) → `dist/swr.js` (main), `dist/swr.mjs` (module), `dist/swr.min.js` (CDN), `dist/swr.css`, `dist/swr.min.css`
- **Global**: `SWR`
- **Types**: `dist/swr.d.ts`, `dist/swr.d.mts` (edit `src/swr.d.ts`; webpack emits it during development and production builds)
- **Dependencies**: none
- **Scripts**: `npm run dev`, `npm run build`, `npm run build:dev`, `npm run watch`, `npm run serve`, `npm run clean`, `npm run test:unit`, `npm run test:browser`, `npm run test:types`, `npm run verify:package`, `npm run prepack`, `npm run test:bundler`, `npm run prepublishOnly`
- **Node.js (development)**: 22.15+ with npm 10+

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source files you will touch before editing. Match existing patterns and the `swr-` CSS prefix. Verify video playback and touch behavior on real devices for interaction changes. See `CONTRIBUTING.md` for package, CI, browser, and physical-device release verification.

## HTML Data Attributes

| Attribute | Values |
|---|---|
| `data-swr` | Roll container flag and auto-initialization hook |
| `data-swr-item` | Marks each child item |
| `data-swr-aspect-ratio` | Aspect ratio such as `"9:16"` |
| `data-swr-loop` | Enable or disable looping |
| `data-swr-autoplay` | Enable or disable autoplay |
| `data-swr-autoplay-interval` | Autoplay interval in milliseconds |
| `data-swr-autoplay-pause-on-interaction` | Pause slide autoplay temporarily during navigation input |
| `data-swr-autoplay-resume-delay` | Temporary pause duration in milliseconds |
| `data-swr-keyboard` | Enable or disable keyboard navigation |
| `data-swr-touch` | Enable or disable touch navigation |
| `data-swr-wheel` | Enable or disable wheel navigation |
| `data-swr-mouse-drag` | Enable or disable mouse dragging |
| `data-swr-transition` | Transition duration in milliseconds |
| `data-swr-swipe-threshold` | Swipe threshold in pixels |

## JavaScript API

```js
const roll = new SWR(container, {
  aspectRatio,           // e.g., "9:16"
  loop: true,
  autoplay: true,
  autoplayInterval: 3000,
  enableKeyboard: true,
  enableTouch: true,
  enableWheel: true,
  enableMouseDrag: true,
  transitionDuration: 300,
  swipeThreshold: 50
})

roll.next()
roll.prev()
roll.goTo(index)
roll.addItem({ type, src })
roll.removeItem(index)
roll.play()
roll.pause()
roll.on(event, callback)
roll.off(event, callback)
roll.destroy()

SWR.initAll(root)            // explicit markup initialization (ESM never auto-initializes)
SWR.getInstance(selector)    // shared instance lookup
```

### Events
`initialized`, `navigationChanged`, `slideStarted`, `slideCompleted`,
`autoplayStart`, `autoplayPause`, `autoplayTick`,
`autoplayPausedTemporarily`, `swipeDetected`, `tapDetected`,
`keyboardEvent`, `wheelDetected`, `dragDetected`, `beforeRender`,
`afterRender`, `itemAdded`, `itemRemoved`, `itemUpdated`,
`itemsCleared`, and `destroy`.

### Production Integration

- Native ESM is `dist/swr.mjs` with `dist/swr.d.mts`; importing it never initializes markup. Call `SWR.initAll(root)` explicitly. CommonJS and CDN constructor exports remain compatible.
- The fixed default ratio is 9:16.
- Custom HTML must be trusted/sanitized by the caller.
- Only active videos may autoplay.
- `initialized` fires in a microtask and `destroy` fires once before subscriptions are cleared.

## Focus Areas

- Vertical transform-based scrolling with smooth transitions
- Media types: video, image, and custom HTML
- Touch/swipe: gesture detection using `swipeThreshold`
- Keyboard: up/down arrows and Space for autoplay
- Mouse: drag and wheel support
- Infinite scrolling: seamless wrap-around without DOM duplication issues
- Dynamic item management: keep media, navigation, and rendered DOM state aligned
- Aspect ratio enforcement
- TypeScript declarations: edit `src/swr.d.ts`; webpack emits it to `dist/swr.d.ts` during development and production builds

## Implementation Guidance

- Preserve backward compatibility for all methods, event names, and option keys
- Test touch behavior on mobile devices (iOS Safari, Android Chrome)
- Video autoplay policies: handle muted autoplay requirement
- Verify infinite scroll doesn't leak DOM nodes or memory
- After changing the public API, update `src/swr.d.ts`, run both builds, and confirm `dist/swr.d.ts` is present in the package output

## Validation

```bash
npm run build
npm run build:dev
npm run verify:package
npm run serve        # local preview at http://127.0.0.1:8080
npm run test:unit    # unit tests
npm run test:types
npm run test:browser
```

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
