<script setup lang="ts">
/**
 * A large product block for the home page: logo, name, pitch and actions on one side, screenshots crossfading in
 * a frame on the other. `frame="browser"` draws a window bar (web apps), `frame="screen"` a dark bezel, and
 * `frame="bmbt"` puts the shots in the BMW 16:9 on-board monitor (the bezel picture NavX's emulator uses): the head
 * unit's 400×234 picture stretched across the panel the way the monitor shows it, with crisp pixels. Cycling pauses on hover or focus and never runs for users who
 * ask for reduced motion; the dots pick a shot by hand.
 */
import { onBeforeUnmount, onMounted, ref } from "vue";
import { withBase } from "vitepress";

interface Shot {
  src: string;
  caption: string;
}

const props = withDefaults(
  defineProps<{
    name: string;
    logo: string;
    tagline: string;
    shots: Shot[];
    href: string;
    hrefLabel?: string;
    secondary?: string;
    secondaryLabel?: string;
    badge?: string;
    frame?: "browser" | "screen" | "bmbt";
    reverse?: boolean;
    url?: string;
  }>(),
  { hrefLabel: "Open", frame: "browser", reverse: false },
);

const current = ref(0);
const paused = ref(false);
let timer: number | undefined;

function show(i: number): void {
  current.value = (i + props.shots.length) % props.shots.length;
}

onMounted(() => {
  if (window.matchMedia("(prefers-reduced-motion: reduce)").matches || props.shots.length < 2) return;
  timer = window.setInterval(() => {
    if (!paused.value && !document.hidden) show(current.value + 1);
  }, 4500);
});
onBeforeUnmount(() => window.clearInterval(timer));

const external = (href: string) => /^https?:\/\//.test(href);
</script>

<template>
  <section class="pf" :class="{ reverse }">
    <div class="pf-text">
      <div class="pf-brand">
        <img class="pf-logo" :src="withBase(logo)" alt="" width="56" height="56" />
        <div>
          <h2 class="pf-name">{{ name }}</h2>
          <p v-if="badge" class="pf-badge">{{ badge }}</p>
        </div>
      </div>
      <p class="pf-tagline">{{ tagline }}</p>
      <div class="pf-body"><slot /></div>
      <div class="pf-actions">
        <a class="pf-btn primary" :href="href" :target="external(href) ? '_blank' : undefined" rel="noopener">
          {{ hrefLabel }}<span v-if="external(href)" aria-hidden="true"> ↗</span>
        </a>
        <a v-if="secondary" class="pf-btn" :href="external(secondary) ? secondary : withBase(secondary)" :target="external(secondary) ? '_blank' : undefined" rel="noopener">
          {{ secondaryLabel }}<span v-if="external(secondary)" aria-hidden="true"> ↗</span>
        </a>
      </div>
    </div>

    <figure
      class="pf-media"
      @mouseenter="paused = true"
      @mouseleave="paused = false"
      @focusin="paused = true"
      @focusout="paused = false"
    >
      <div v-if="frame === 'bmbt'" class="pf-bmbt" :style="{ backgroundImage: `url(${withBase('/featured/navx/bmbt.webp')})` }">
        <div class="pf-stage bmbt">
          <img
            v-for="(s, i) in shots"
            :key="s.src"
            :src="withBase(s.src)"
            :alt="s.caption"
            :class="{ on: i === current }"
            :aria-hidden="i !== current"
            loading="lazy"
            decoding="async"
          />
        </div>
      </div>
      <div v-else class="pf-frame" :class="frame">
        <div v-if="frame === 'browser'" class="pf-bar" aria-hidden="true">
          <span /><span /><span />
          <em v-if="url">{{ url }}</em>
        </div>
        <div class="pf-stage" :class="frame">
          <img
            v-for="(s, i) in shots"
            :key="s.src"
            :src="withBase(s.src)"
            :alt="s.caption"
            :class="{ on: i === current }"
            :aria-hidden="i !== current"
            loading="lazy"
            decoding="async"
          />
        </div>
      </div>
      <figcaption>
        <span class="pf-caption" aria-live="polite">{{ shots[current]?.caption }}</span>
        <span class="pf-dots" role="tablist" :aria-label="`${name} screenshots`">
          <button
            v-for="(s, i) in shots"
            :key="s.src"
            type="button"
            role="tab"
            :aria-selected="i === current"
            :aria-label="s.caption"
            :class="{ on: i === current }"
            @click="show(i)"
          />
        </span>
      </figcaption>
    </figure>
  </section>
</template>

<style scoped>
.pf {
  display: grid;
  grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
  gap: 48px;
  align-items: center;
  padding: 56px 0;
}
.pf.reverse {
  grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
}
.pf.reverse .pf-text {
  order: 2;
}
@media (max-width: 900px) {
  .pf,
  .pf.reverse {
    grid-template-columns: minmax(0, 1fr);
    gap: 28px;
    padding: 40px 0;
  }
  .pf.reverse .pf-text {
    order: 0;
  }
}

.pf-brand {
  display: flex;
  align-items: center;
  gap: 16px;
}
.pf-logo {
  width: 56px;
  height: 56px;
  border-radius: 14px;
  flex-shrink: 0;
}
.pf-name {
  margin: 0;
  border: 0;
  padding: 0;
  font-size: 40px;
  line-height: 1;
  font-weight: 700;
  letter-spacing: 0.06em;
}
.pf-badge {
  margin: 8px 0 0;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--vp-c-text-3);
}
.pf-tagline {
  margin: 20px 0 0;
  font-size: 22px;
  line-height: 1.35;
  font-weight: 600;
  color: var(--vp-c-text-1);
}
.pf-body {
  margin-top: 12px;
  font-size: 15px;
  line-height: 1.65;
  color: var(--vp-c-text-2);
}
.pf-body :deep(p) {
  margin: 0 0 12px;
}
.pf-body :deep(ul) {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 10px 20px;
  margin: 16px 0 0;
  padding: 0;
  list-style: none;
}
.pf-body :deep(li) {
  font-size: 14px;
  line-height: 1.45;
}
.pf-body :deep(li strong) {
  display: block;
  color: var(--vp-c-text-1);
}
.pf-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 28px;
}
.pf-btn {
  display: inline-flex;
  align-items: center;
  border: 1px solid var(--vp-c-divider);
  border-radius: 20px;
  padding: 0 20px;
  line-height: 38px;
  font-size: 14px;
  font-weight: 600;
  color: var(--vp-c-text-1);
  text-decoration: none;
  transition: border-color 0.2s, background-color 0.2s;
}
.pf-btn:hover {
  border-color: var(--vp-c-brand-1);
}
.pf-btn.primary {
  border-color: var(--vp-c-brand-1);
  background: var(--vp-c-brand-1);
  color: #fff;
}
.pf-btn.primary:hover {
  background: var(--vp-c-brand-2);
}

.pf-media {
  margin: 0;
}
.pf-frame {
  overflow: hidden;
  border: 1px solid var(--vp-c-divider);
  border-radius: 14px;
  background: var(--vp-c-bg-elv);
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.06), 0 24px 48px -20px rgba(15, 23, 42, 0.28);
}
.pf-frame.screen {
  padding: 14px;
  border-color: #1b2338;
  border-radius: 18px;
  background: linear-gradient(180deg, #1a2236, #0b1020);
}
.pf-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  height: 30px;
  padding: 0 12px;
  border-bottom: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg-soft);
}
.pf-bar span {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--vp-c-divider);
}
.pf-bar em {
  margin: 0 auto;
  padding-right: 40px;
  font-size: 11px;
  font-style: normal;
  color: var(--vp-c-text-3);
}
.pf-stage {
  position: relative;
  aspect-ratio: 16 / 10;
}
.pf-stage.screen {
  aspect-ratio: 400 / 234;
  overflow: hidden;
  border-radius: 4px;
}
.pf-stage img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: top left;
  opacity: 0;
  transition: opacity 0.7s ease;
}
.pf-stage.screen img {
  object-fit: contain;
  image-rendering: pixelated;
}
/* The 16:9 monitor, cut out along its shell (transparent around it, so no box): the panel sits at 502,142
   (1259×693) in the 2264×1040 picture. The shadow follows the bezel's shape. */
.pf-bmbt {
  position: relative;
  aspect-ratio: 2264 / 1040;
  background-size: 100% 100%;
  filter: drop-shadow(0 18px 24px rgba(15, 23, 42, 0.28));
}
.pf-stage.bmbt {
  position: absolute;
  left: 22.173%;
  top: 13.654%;
  width: 55.61%;
  height: 66.635%;
  aspect-ratio: auto;
  overflow: hidden;
}
.pf-stage.bmbt img {
  object-fit: fill;
  image-rendering: pixelated;
}
.pf-stage img.on {
  opacity: 1;
}

figcaption {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-top: 14px;
  font-size: 13px;
  color: var(--vp-c-text-2);
}
.pf-dots {
  display: flex;
  gap: 6px;
  flex-shrink: 0;
}
.pf-dots button {
  width: 8px;
  height: 8px;
  padding: 0;
  border-radius: 999px;
  background: var(--vp-c-divider);
  transition: width 0.25s, background-color 0.25s;
}
.pf-dots button.on {
  width: 22px;
  background: var(--vp-c-brand-1);
}
</style>
