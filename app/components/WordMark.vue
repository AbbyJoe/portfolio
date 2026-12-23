<template>
  <svg class="overflow-visible" viewBox="0 5 94 48" fill="none" aria-hidden="true">
    <defs>
      <radialGradient :id="`${id}-moon`" cx=".32" cy=".28" r=".85">
        <stop offset="0" stop-color="#eef4ff" />
        <stop offset=".4" stop-color="#8fb2ff" />
        <stop offset=".75" stop-color="#4a6fe0" />
        <stop offset="1" stop-color="#23356f" />
      </radialGradient>
    </defs>

    <!-- Drawn first so it passes behind the letters on its lap -->
    <circle class="moon" r="3.7" :fill="`url(#${id}-moon)`" />

    <g stroke="currentColor" stroke-width="4.6">
      <!-- a -->
      <circle cx="12" cy="30" r="9" />
      <path d="M21 30v11.3" />
      <!-- bb, sharing a wall -->
      <path d="M29 30V8M47 30V8" />
      <circle cx="38" cy="30" r="9" />
      <circle cx="56" cy="30" r="9" />
      <!-- y -->
      <path d="M73 18.7V30a9 9 0 0 0 18 0V18.7" />
    </g>
    <!-- The y's tail, tapering into the moon's orbit -->
    <path d="M93.3 29C93.3 54 48 56 14 48.2C48 51.5 88.7 49 88.7 29Z" fill="currentColor" />
  </svg>
</template>

<script setup lang="ts">
const id = useId()
</script>

<style scoped>
.moon {
  offset-path: path('M7 46.5A46.4 27 -14 0 1 89 9.5A46.4 27 -14 0 1 7 46.5');
  offset-rotate: 0deg;
  offset-distance: 0%;
  transition: offset-distance 1.6s cubic-bezier(0.6, 0, 0.2, 1);
}

a:hover .moon,
a:focus-visible .moon {
  offset-distance: 100%;
}
</style>
