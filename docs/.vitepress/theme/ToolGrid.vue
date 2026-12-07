<script setup lang="ts">
/**
 * A section of tool cards for the home page: a title and one line of intro, then cards that each link to the
 * tool's overview page, with an optional direct link (the live app or wiki) and a small badge ("Sign-in",
 * "Frozen"). `muted` is for the legacy row: quieter cards, same links.
 */
import { withBase } from "vitepress";

interface Tool {
  name: string;
  details: string;
  /** The overview page on this site. */
  link: string;
  /** The live app / wiki, opened in a new tab. */
  open?: string;
  openLabel?: string;
  badge?: string;
}

withDefaults(defineProps<{ title: string; intro?: string; tools: Tool[]; muted?: boolean; id?: string }>(), {
  muted: false,
});
</script>

<template>
  <section class="tg" :class="{ muted }" :id="id">
    <h2 class="tg-title">{{ title }}</h2>
    <p v-if="intro" class="tg-intro">{{ intro }}</p>
    <ul class="tg-grid">
      <li v-for="t in tools" :key="t.name" class="tg-card">
        <a class="tg-main" :href="withBase(t.link)">
          <span class="tg-head">
            <span class="tg-name">{{ t.name }}</span>
            <span v-if="t.badge" class="tg-badge">{{ t.badge }}</span>
          </span>
          <span class="tg-details">{{ t.details }}</span>
        </a>
        <a v-if="t.open" class="tg-open" :href="t.open" target="_blank" rel="noopener">{{ t.openLabel ?? "Open" }} ↗</a>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.tg {
  padding: 48px 0 40px;
  border-top: 1px solid var(--vp-c-divider);
}
.tg-title {
  margin: 0;
  border: 0;
  padding: 0;
  font-size: 26px;
  font-weight: 700;
  letter-spacing: -0.01em;
}
.tg-intro {
  max-width: 680px;
  margin: 8px 0 0;
  font-size: 15px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}
.tg-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
  margin: 24px 0 0;
  padding: 0;
  list-style: none;
}
.tg-card {
  /* .vp-doc spaces list items (li + li); cards sit on the grid instead. */
  margin: 0 !important;
  position: relative;
  display: flex;
  flex-direction: column;
  border: 1px solid var(--vp-c-divider);
  border-radius: 12px;
  background: var(--vp-c-bg-elv);
  transition: border-color 0.2s, transform 0.2s, box-shadow 0.2s;
}
.tg-card:hover {
  border-color: var(--vp-c-brand-1);
  transform: translateY(-1px);
  box-shadow: 0 12px 28px -16px rgba(15, 23, 42, 0.3);
}
.tg-main {
  flex: 1;
  display: block;
  padding: 18px 18px 14px;
  color: inherit;
  text-decoration: none;
}
.tg-head {
  display: flex;
  align-items: center;
  gap: 8px;
}
.tg-name {
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0.04em;
  color: var(--vp-c-text-1);
}
.tg-badge {
  border-radius: 999px;
  padding: 1px 8px;
  font-size: 11px;
  font-weight: 600;
  background: var(--vp-c-bg-soft);
  color: var(--vp-c-text-2);
}
.tg-details {
  display: block;
  margin-top: 6px;
  font-size: 14px;
  line-height: 1.5;
  color: var(--vp-c-text-2);
}
.tg-open {
  align-self: flex-start;
  margin: 0 18px 16px;
  font-size: 13px;
  font-weight: 600;
  color: var(--vp-c-brand-1);
  text-decoration: none;
}
.tg-open:hover {
  text-decoration: underline;
}

.tg.muted .tg-card {
  background: transparent;
  border-style: dashed;
}
.tg.muted .tg-card:hover {
  transform: none;
  box-shadow: none;
}
.tg.muted .tg-name {
  color: var(--vp-c-text-2);
}
</style>
