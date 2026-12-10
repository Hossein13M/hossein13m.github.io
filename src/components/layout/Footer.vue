<script setup lang="ts">
import { site } from '@/data/site';

const year = new Date().getFullYear();
</script>

<template>
  <footer class="shrink-0 py-4 text-center">
    <p class="footer-copy">
      © {{ year }}
      <a :href="site.url">{{ site.name }}</a>
    </p>
  </footer>
</template>

<style scoped>
@reference '../../assets/css/main.css';

.footer-copy {
  font-size: calc(0.875rem - 1px);
  color: var(--color-muted);
}

.footer-copy a {
  color: inherit;
}

@variant sm {
  .footer-copy {
    font-size: calc(0.875rem - 2px);
  }
}
</style>
