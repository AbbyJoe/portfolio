<template>
  <svg class="overflow-visible" viewBox="0 6 40 30" fill="none" aria-hidden="true">
    <defs>
      <radialGradient :id="`${id}-moon`" cx=".32" cy=".28" r=".85">
        <stop offset="0" stop-color="#eef4ff" />
        <stop offset=".4" stop-color="#8fb2ff" />
        <stop offset=".75" stop-color="#4a6fe0" />
        <stop offset="1" stop-color="#23356f" />
      </radialGradient>
      <!-- Cuts a thin gap in the letter where the ring crosses in front of it -->
      <mask :id="`${id}-gap`" maskUnits="userSpaceOnUse" x="0" y="0" width="40" height="40">
        <rect width="40" height="40" fill="#fff" />
        <g class="orbit"><path :d="front" stroke="#000" stroke-width="4.2" /></g>
      </mask>
    </defs>

    <g class="orbit">
      <path :d="back" class="stroke-[#8fb2ff]/60 light:stroke-[#3563e0]/55" stroke-width="1.7" />
      <circle class="moon moon-back" r="2.9" :fill="`url(#${id}-moon)`" />
    </g>

    <g :mask="`url(#${id}-gap)`" stroke="currentColor" stroke-width="4.6">
      <circle cx="19" cy="21" r="10" />
      <path d="M29 21v12.3" />
    </g>

    <g class="orbit">
      <path :d="front" class="stroke-[#8fb2ff] light:stroke-[#3563e0]" stroke-width="1.7" />
      <circle class="moon moon-front" r="2.9" :fill="`url(#${id}-moon)`" />
    </g>
  </svg>
</template>

<script setup lang="ts">
const id = useId()
const front = 'M37.5 21A18.5 5.4 0 0 1 .5 21'
const back = 'M.5 21A18.5 5.4 0 0 1 37.5 21'
</script>

<style scoped>
.orbit {
  transform-origin: 19px 21px;
  rotate: -24deg;
  transition: rotate 0.7s cubic-bezier(0.2, 0.7, 0.2, 1);
}

a:hover .orbit,
a:focus-visible .orbit {
  rotate: 16deg;
}

/* The moon is drawn twice, behind and in front of the letter. Each copy shows for its half of the lap. */
.moon {
  offset-path: path('M37.5 21A18.5 5.4 0 0 1 .5 21A18.5 5.4 0 0 1 37.5 21');
  offset-rotate: 0deg;
  animation: lap 9s linear infinite, front-half 9s step-end infinite;
}

.moon-back {
  opacity: 0;
  animation-name: lap, back-half;
}

@keyframes lap {
  to { offset-distance: 100%; }
}

@keyframes front-half {
  0% { opacity: 1; }
  50%, 100% { opacity: 0; }
}

@keyframes back-half {
  0% { opacity: 0; }
  50%, 100% { opacity: 1; }
}
</style>
