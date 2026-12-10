<script setup lang="ts">
import { mainNav } from '@/data/navigation';

const route = useRoute();
</script>

<template>
  <nav class="app-nav" aria-label="Main">
    <div class="nav-links">
      <NuxtLink
        v-for="item in mainNav"
        :key="item.path"
        :to="item.path"
        prefetch-on="interaction"
        class="nav-link"
        :class="{ 'is-active': route.path === item.path }"
        :title="item.title"
        :aria-label="item.title"
      >
        <span>{{ item.title }}</span>
      </NuxtLink>
    </div>
  </nav>
</template>

<style scoped>
.app-nav {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  min-width: 0;
  flex: 1;
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: flex-end;
  gap: 0.5rem 0.75rem;
}

.nav-link {
  display: inline-flex;
  align-items: center;
  font-size: calc(0.875rem + 2px);
  color: var(--color-fg);
  opacity: 0.6;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.nav-link:hover,
.nav-link.is-active,
.nav-link:focus-visible {
  opacity: 1;
}

.nav-link:focus-visible {
  outline: 2px solid var(--color-fg-deeper);
  outline-offset: 3px;
}

.nav-link.is-active {
  font-weight: 500;
}
</style>
