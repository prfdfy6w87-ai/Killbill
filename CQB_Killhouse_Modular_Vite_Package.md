# CQB Killhouse — Modular Vite / Three.js Project Template (Chunks, HMR & Plugin Hooks)

Companion modular package to `CQB_Killhouse_Vite_ThreeJS_Template.html` (single-file standalone build).
Designed so **combat logic**, **GLSL shaders**, and **balance/tuning tables** live in isolated Vite chunks and hot-patch independently via HMR and runtime plugin hooks without rebuilding the monolithic bundle.

---

## 1. Directory Structure

```text
cqb-killhouse/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js                 # Bootstrap, renderer, 60 Hz fixed-step loop, HMR wiring
    ├── core/
    │   ├── fsm.js              # Game state machine (BOOT -> TITLE -> PLAYING -> BOSS_SHIFT)
    │   ├── pluginHost.js       # Runtime plugin registry & lifecycle hooks
    │   └── drsGovernor.js      # 30-frame rolling FPS governor (High / Medium / Low)
    ├── chunks/
    │   ├── logic.js            # Combat actions (Hold-to-Prime, CAR Parry, Focus)
    │   ├── audio.js            # Procedural Web Audio synthesizer (rain, prime hum, parry)
    │   ├── weather.js          # Batched rain ring buffer, wind vector & stage lighting
    │   └── touch.js            # Touch control presets (Auto / Twin-Stick / Gyro + Claw)
    ├── shaders/
    │   ├── wetFloor.frag       # Procedural wet sheen & ripple shader (HMR-patchable)
    │   └── breachFog.frag      # Stage-tinted volumetric-style haze shader
    └── data/
        └── balance.json        # Weapon damage, prime curve, parry window & stage presets
```

---

## 2. `vite.config.js` — Independent Manual Chunks & Plugin Hook

```js
import { defineConfig } from 'vite';

// Custom Vite plugin: broadcasts custom HMR events when balance or shader files change
function killhouseLivePatchPlugin() {
  return {
    name: 'cqb-killhouse-live-patch',
    handleHotUpdate({ file, server }) {
      if (file.endsWith('balance.json')) {
        server.ws.send({ type: 'custom', event: 'killhouse:balance-patch', data: { file } });
        return [];
      }
      if (file.endsWith('.frag') || file.endsWith('.vert')) {
        server.ws.send({ type: 'custom', event: 'killhouse:shader-patch', data: { file } });
        return [];
      }
    },
  };
}

export default defineConfig({
  plugins: [killhouseLivePatchPlugin()],
  build: {
    target: 'es2022',
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules/three')) return 'vendor-three';
          if (id.includes('/src/chunks/logic')) return 'chunk-logic';
          if (id.includes('/src/chunks/weather') || id.includes('/src/shaders/')) return 'chunk-weather-shaders';
          if (id.includes('/src/chunks/audio')) return 'chunk-audio';
          if (id.includes('/src/data/balance')) return 'chunk-balance';
        },
      },
    },
  },
});
```

---

## 3. `src/core/pluginHost.js` — Hot-Patchable Plugin Registry

```js
export class PluginHost {
  constructor() {
    this.hooks = new Map(); // hookName -> Set<fn>
    this.plugins = new Map(); // pluginId -> { dispose? }
  }

  register(id, plugin, api) {
    if (this.plugins.has(id)) {
      this.plugins.get(id).dispose?.();
    }
    const offs = [];
    const on = (hook, fn) => {
      if (!this.hooks.has(hook)) this.hooks.set(hook, new Set());
      this.hooks.get(hook).add(fn);
      offs.push(() => this.hooks.get(hook)?.delete(fn));
    };
    const cleanup = plugin.setup({ ...api, on });
    this.plugins.set(id, {
      dispose: () => {
        offs.forEach(fn => fn());
        if (typeof cleanup === 'function') cleanup();
      },
    });
  }

  emit(hook, payload) {
    const fns = this.hooks.get(hook);
    if (!fns) return;
    for (const fn of fns) fn(payload);
  }
}
```

**Supported Hooks:**
- `on('tick', ({ dt, rawDt, state }))`
- `on('fire', ({ power, target }))`
- `on('parry', ({ windowSec }))`
- `on('stage:change', ({ stage, preset }))`
- `on('balance:update', (nextBalance))`
- `on('shader:reload', ({ id, source }))`

---

## 4. `src/data/balance.json` — Decoupled Tuning Table

```json
{
  "player": { "moveSpeed": 6.5, "focusTimeScale": 0.42, "focusDrainPerSec": 28, "focusRegenPerSec": 18 },
  "weapon": { "baseDamage": 45, "primeBonusDamage": 65, "primeRatePerSec": 1.15 },
  "parry":  { "windowSec": 0.28, "flashDurationSec": 0.28 },
  "drs": {
    "high":   { "dprCap": 2.0, "minScale": 0.75, "maxScale": 1.0,  "rainCount": 420 },
    "medium": { "dprCap": 1.5, "minScale": 0.60, "maxScale": 0.90, "rainCount": 210 },
    "low":    { "dprCap": 1.0, "minScale": 0.50, "maxScale": 0.75, "rainCount": 90 }
  }
}
```

---

## 5. HMR Wiring in `src/main.js`

```js
import { PluginHost } from './core/pluginHost.js';
import balanceData from './data/balance.json';

export const plugins = new PluginHost();
export let balance = { ...balanceData };

if (import.meta.hot) {
  import.meta.hot.accept('./data/balance.json', (mod) => {
    if (!mod) return;
    balance = { ...mod.default };
    plugins.emit('balance:update', balance);
  });

  import.meta.hot.accept('./chunks/logic.js', (mod) => {
    if (mod?.logicPlugin) plugins.register('core-logic', mod.logicPlugin, { balance });
  });

  import.meta.hot.on('killhouse:shader-patch', async ({ file }) => {
    const res = await fetch(`/${file.split('/src/')[1]}?t=${Date.now()}`);
    const source = await res.text();
    plugins.emit('shader:reload', { id: file, source });
  });
}
```

---

## 6. Quick Start

```bash
npm create vite@latest cqb-killhouse -- --template vanilla
cd cqb-killhouse
npm install three
# Copy the modular files above into src/ and vite.config.js
npm run dev     # Live HMR patching for logic, shaders & balance
npm run build   # Outputs split chunks: vendor-three, chunk-logic, chunk-weather-shaders, chunk-audio, chunk-balance
```
