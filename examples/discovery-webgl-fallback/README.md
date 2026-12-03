# Keeping a 3D graphics failure from crashing the homepage

December 2026 · [Live site](https://angelineespiritu.ca)

## What I saw

An AI-assisted audit surfaced a problem I hadn’t seen when browsing my own portfolio. If the browser couldn’t use WebGL to draw 3D graphics, the entire homepage showed an error. That could affect a recruiter opening my link in a hiring tool’s built-in preview if that preview couldn’t use WebGL.

I tested the finding myself by launching Chrome with WebGL disabled (`--disable-webgl`). The homepage showed “This page couldn’t load.” The same homepage opened in my regular Incognito window, and a direct case-study link still worked in the WebGL-disabled session.

![Production homepage with WebGL disabled: the "This page couldn't load" error screen](./assets/before-no-webgl-desktop-1440.png)

My first theory was that the opening intro was the problem. It draws on a 2D canvas, but the animated rock in the Discovery section uses Three.js and WebGL.

## How we isolated it

I asked Cursor to investigate before changing any code, and to reproduce it on production first.

- Cursor ran system Chrome with the real `--disable-webgl` flag against the live site and got the same error screen. The console showed `THREE.WebGLRenderer: A WebGL context could not be created` followed by an uncaught `Error creating WebGL context.`
- The rock's component, `WorkSpecimen`, created its renderer in a `useEffect` with no guard. That effect runs when the homepage loads, not when a visitor scrolls to Discovery. When WebGL is off, `new THREE.WebGLRenderer()` throws. The page has no error boundary, so the throw reached Next.js's built-in global error screen and replaced the whole page.
- Case-study pages never mount the rock, which is why they kept working. The intro was not involved.

## What I decided

My proposal was a still image of the rock, shown from the start and kept until the animated rock draws its first frame. Cursor checked that against the code and planned it. I approved these specifics before anything was built:

- **One still, exported from the real scene.** The rock's canvas is always square and its camera is fixed, so one image fits every layout, including both sides of the 960px breakpoint. It is a 1240 × 1240 transparent WebP, 36 KB. Cursor exported it once from the actual Three.js rock at the first frame the animation draws, using a temporary local patch that is not in the repo. Compared to the live first frame, the average pixel difference is about 0.3 out of 255. If the rock's design changes, the still needs to be re-exported.
- **An instant swap.** The still is in the page HTML. The live canvas replaces it one frame after its first successful render, so there is no fade and no flash.
- **Failure stays inside the rock.** If the renderer, scene, shaders, a draw call, or a resize fails, or the browser drops the WebGL context later, the 3D work is stopped and disposed, and the still stays or comes back. If the context is restored, the live rock returns.
- **The desktop connector lines keep working in fallback**, including on resize, and are cleared along with their listeners when the page unmounts. If the connector layout itself fails, the lines are hidden and the page still works.
- **Links never depend on the still.** If the image itself fails to load, it's hidden (no broken-image icon), and the cards and links still work.
- **A separate worktree.** I kept the fix in a separate worktree so I could review and test it independently.

```mermaid
stateDiagram-v2
    state "Still image" as Still
    state "Animated rock" as Live

    [*] --> Still
    Still --> Live: A frame renders successfully
    Still --> Still: WebGL unavailable or setup fails
    Live --> Still: Rendering fails or WebGL is lost
```

*The rock starts as a still image and switches to animation after the browser draws a frame.*

The core of the fallback, trimmed from `components/work-specimen.tsx`:

```ts
const fallBackToStill = (error: unknown) => {
  console.warn('[WorkSpecimen] Live rock unavailable; showing the still image.', error)
  stopLive()   // cancel frames, dispose renderer and scene
  showStill()  // reset to the opening pose, show the still, re-lay out connectors
}

// Start live; if anything throws, the still stays.
try {
  live = createLiveRock(canvas, camera, pivot)
  resizeLive()
  tick()
} catch (error) {
  fallBackToStill(error)
}
```

Sizing moved from JavaScript to CSS so the still, the canvas, and the page before any script runs all share one box:

```css
.home-page #specimen-wrap { width: min(50%, 620px); }
.home-page .specimen-frame { position: relative; flex: 0 0 100%; aspect-ratio: 1 / 1; }

.home-page #specimen-wrap:not([data-phase='live']) #specimen-c,
.home-page #specimen-wrap[data-phase='live'] .specimen-still { visibility: hidden; }
```

## What I checked

### Before and after

**Before the fix**, on production with WebGL disabled, the desktop error screen is the one at the top of this page. At phone width the result was the same:

![Before: error screen at 390 wide](./assets/before-no-webgl-mobile-390.png)

**After the fix**, the live site with WebGL disabled. The homepage opens, and the Discovery rock is the still, with the connectors in place on desktop.

![After: live site, WebGL disabled, 1440 wide](./assets/live-no-webgl-desktop-1440.png)

*WebGL off. The saved still matches the pose and framing of the animated rock.*

![After: live site, WebGL disabled, 390 wide](./assets/live-no-webgl-mobile-390.png)

**After the fix**, with WebGL on, the live rock replaces the still and animates.

![After: live site, WebGL enabled, 1440 wide](./assets/live-webgl-desktop-1440.png)

*WebGL on. The live 3D rock starts in nearly the same pose as the still, then begins to move.*

### Validation

**What I checked myself**

- **On the Vercel Preview, before release:** in desktop Chrome with WebGL disabled, the still appeared. In regular desktop Chrome, the animation loaded.
- **On the live site, after release, on an actual iPhone in Safari:** I opened the homepage and confirmed that the rock animated.
- **On the live site, after release, in desktop Chrome launched with `--disable-webgl`:** I opened the homepage and confirmed that Discovery showed the still.

**What Cursor checked**

Cursor ran Playwright checks in headless Chrome at desktop and emulated mobile widths. The WebGL-off runs used `--disable-webgl`, and the WebGL-on runs used software rendering.

- **Before release** (development and production builds):
  - With WebGL off, a fresh visit, finishing the intro and skipping it, opening all three case studies from Discovery without a reload, and returning Home each time all worked with no error screen.
  - With WebGL on, the still appeared first and the live canvas replaced it. Losing the context after the rock started brought the still back, and restoring it brought the live rock back.
  - Failures injected on purpose (scene setup, shader link, a draw call after the rock was live, connector layout) were each contained.
  - Layout stayed within 0.3 px of the old layout at 390, 768, 960, 961, and 1440 px wide.
- **On the live site, after release** (40 of 40 checks passed):
  - With WebGL disabled, at desktop and emulated mobile widths, the homepage opened and Discovery showed the still. All three case studies opened from Discovery and returned Home, via the nav link and via Back, with no error screen and no uncaught errors.
  - With WebGL enabled, the live canvas was active, and the canvas image changed on each of four captures taken over about 6 seconds, so the rock animates. Context loss and restore behaved the same as before release.

## My role and Cursor's

I reproduced the failure, asked Cursor to investigate before changing any code, and proposed the still-image fallback. I approved the file spec and the failure behavior, and I verified the fix myself on the Preview and on the live site. Cursor reproduced the crash on production, traced it to the unguarded renderer, planned and built the fix, exported the still from the real scene, ran the automated browser checks, and verified the live site after deployment.
