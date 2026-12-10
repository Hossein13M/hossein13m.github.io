<script setup lang="ts">
import { site } from '@/data/site';
</script>

<template>
  <NuxtLink
    to="/"
    class="app-logo-link select-none outline-none"
    :aria-label="`${site.name} — Home`"
  >
    Home
  </NuxtLink>
</template>

<style scoped>
.app-logo-link {
  display: inline-flex;
  align-items: center;
  flex-shrink: 0;
  font-size: calc(0.875rem + 2px);
  font-weight: 500;
  line-height: 1;
  color: var(--color-fg);
  opacity: 0.6;
  transition: opacity 0.2s ease;
}

.app-logo-link:hover {
  opacity: 1;
}
</style>
