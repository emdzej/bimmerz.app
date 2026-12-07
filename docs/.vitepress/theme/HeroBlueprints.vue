<script setup lang="ts">
/**
 * The home hero's image: side-elevation blueprints of classic chassis, crossfading. The drawings carry the
 * M-tricolour gradient baked into their lines over transparency, so the crossfade is two plain images changing
 * opacity: no CSS masks on the moving layers. (A mask image is only decoded when its layer is about to paint, so
 * a masked layer fading in showed the bare gradient for a few frames.) The next drawing is decoded before each
 * switch; only the outgoing, current and next drawings are in the DOM. Honours prefers-reduced-motion.
 * Same drawings as PROBE's start screen.
 */
import { onBeforeUnmount, onMounted, ref } from "vue";
import { withBase } from "vitepress";

const CARS = ["E30", "E31", "E34", "E36", "E38", "E39", "E46", "E52", "E53", "E83", "E85", "R50"];
const HOLD_MS = 5000;

const index = ref(0);
const prev = ref<number | null>(null);
let timer: number | undefined;
let stopped = false;

const src = (i: number) => withBase(`/blueprints/${CARS[i]!.toLowerCase()}.webp`);
const nextOf = (i: number) => (i + 1) % CARS.length;

/** Decode the next drawing, then switch to it; a failed decode just tries again next round. */
async function advance(): Promise<void> {
  if (document.hidden) return;
  const n = nextOf(index.value);
  const img = new Image();
  img.src = src(n);
  try {
    await img.decode();
  } catch {
    return;
  }
  if (stopped) return;
  prev.value = index.value;
  index.value = n;
}

onMounted(() => {
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  timer = window.setInterval(() => void advance(), HOLD_MS);
});
onBeforeUnmount(() => {
  stopped = true;
  window.clearInterval(timer);
});

/** In the DOM: the outgoing drawing (still fading), the current one, and the next (so it is fetched early). */
const shown = (i: number) => i === index.value || i === prev.value || i === nextOf(index.value);
</script>

<template>
  <div class="hb" aria-hidden="true">
    <template v-for="(code, i) in CARS" :key="code">
      <img v-if="shown(i)" class="hb-car" :class="{ on: i === index }" :src="src(i)" alt="" decoding="async" />
    </template>
    <span class="hb-code">{{ CARS[index] }}</span>
  </div>
</template>

<style scoped>
.hb {
  position: relative;
  width: min(100%, 620px);
  aspect-ratio: 2000 / 848;
  margin: 0 auto;
  /* Soften the drawing's edges (its dimension lines). A static gradient: nothing to load, nothing animating. */
  mask-image: radial-gradient(ellipse at 55% 55%, black 50%, transparent 82%);
}
.hb-car {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  transform: scale(1.03);
  transition: opacity 1.6s ease-in-out, transform 1.6s ease-in-out;
}
.hb-car.on {
  opacity: 0.8;
  transform: scale(1);
}
.hb-code {
  position: absolute;
  right: 4%;
  bottom: -6%;
  font-family: var(--vp-font-family-mono);
  font-size: 12px;
  letter-spacing: 0.3em;
  color: var(--vp-c-text-3);
}
</style>

<style>
/* Not scoped: Vue turns `:global(.dark) .hb-car` in a scoped block into a bare `.dark` rule, which filtered the
   whole page in dark mode. The baked navy reads too dark on the navy page; lift the lines instead of shipping a
   second set. */
.dark .hb .hb-car {
  filter: brightness(2.6) saturate(0.9);
}
.dark .hb .hb-car.on {
  opacity: 0.85;
}
</style>
