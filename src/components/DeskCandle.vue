<script setup lang="ts">
/**
 * The desk candle. Sits unlit on the desk; the match hand lights it
 * when the room goes dark with no other light source. Clickable while
 * lit — blow it out, and it stays out until the hand lights it again.
 */
defineProps<{
  lit: boolean;
  /** True for a couple of seconds after the flame is snuffed. */
  smoking: boolean;
}>();
const emit = defineEmits<{
  blowOut: [];
}>();
</script>

<template>
  <button
    class="desk-candle"
    :class="{ lit }"
    :aria-label="lit ? 'Blow out the candle' : 'An unlit candle'"
    :disabled="!lit"
    @click="emit('blowOut')"
  >
    <svg viewBox="0 0 60 90" aria-hidden="true">
      <!-- wax -->
      <rect x="20" y="38" width="20" height="42" rx="3" class="wax" />
      <ellipse cx="30" cy="38" rx="10" ry="3.5" class="wax-top" />
      <!-- wick -->
      <rect x="29" y="30" width="2" height="9" rx="1" class="wick" />
      <!-- flame -->
      <g v-if="lit" class="flame">
        <ellipse cx="30" cy="20" rx="7" ry="11" class="flame-outer" />
        <ellipse cx="30" cy="22" rx="3.5" ry="6" class="flame-inner" />
      </g>
      <!-- melted wax drip -->
      <path d="M20 44 q-3 8 1 14 q2 4 4 1 l-1 -15 z" class="drip" />
      <!-- smoke after the flame is snuffed -->
      <g v-if="smoking" class="smoke">
        <path d="M30 30 C 26 22, 34 18, 30 10 C 27 4, 32 -1, 30 -8" class="smoke-wisp s1" />
        <path d="M30 30 C 34 24, 27 20, 31 12" class="smoke-wisp s2" />
      </g>
    </svg>
    <!-- warm glow when lit -->
    <span v-if="lit" class="candle-glow" aria-hidden="true"></span>
  </button>
</template>

<style scoped>
.desk-candle {
  position: absolute;
  /* Left lane of the desk, below the remote but clear of the First Draft.
     Fixed geometry, NOT derived from --desk-h: that variable is defined
     differently in the candle's two mount contexts — the Office slide
     subtracts the nav (calc(100svh - var(--nav-h))) while the binding
     desk uses full 100svh, and .binding-active flips the Office value
     mid-transition — so the same `top` expression landed ~58px apart
     between desk and binding, and jumped when binding started. Anchoring
     to svh with the desk's nav offset baked in (0.8 * 72px = 58px)
     puts the candle in the same spot in every context, in both themes.
     --desk-pl agrees across contexts (120px / 70px mobile), so `left`
     keeps using it, with a fallback if the var is ever absent.
     z-index 850 keeps the wick and flame in front of the bookshelf
     (in the binding the shelf clone sits behind the desk layer). */
  left: calc(38px - var(--desk-pl, 120px));
  top: calc(80svh - 136px);
  width: 44px;
  height: 66px;
  z-index: 850;
  background: none;
  border: none;
  padding: 0;
  cursor: default;
  pointer-events: none;
  opacity: 0.92;
}
@media (max-width: 640px) {
  .desk-candle {
    left: calc(24px - var(--desk-pl, 70px));
    top: calc(76svh - 121px);
    width: 36px;
    height: 54px;
  }
}
.desk-candle.lit {
  cursor: pointer;
  pointer-events: auto;
}
.desk-candle svg {
  width: 100%;
  height: 100%;
  display: block;
  overflow: visible;
}
.wax {
  fill: #7a1819;
  stroke: rgba(45, 10, 8, 0.5);
  stroke-width: 1;
}
.wax-top {
  fill: #96281e;
}
.wick {
  fill: #2a2018;
}
.drip {
  fill: #7a1819;
  opacity: 0.9;
}
.flame-outer {
  fill: #ff9d3c;
  opacity: 0.9;
  transform-origin: 30px 28px;
  animation: flick 0.9s ease-in-out infinite alternate;
}
.flame-inner {
  fill: #ffe9a8;
  transform-origin: 30px 28px;
  animation: flick 0.7s ease-in-out infinite alternate-reverse;
}
@keyframes flick {
  from {
    transform: scaleY(1) skewX(0deg);
  }
  to {
    transform: scaleY(1.12) skewX(3deg);
  }
}
.candle-glow {
  position: absolute;
  left: 50%;
  top: 22%;
  width: 130px;
  height: 130px;
  transform: translate(-50%, -50%);
  background: radial-gradient(
    closest-side,
    rgba(255, 170, 70, 0.28) 0%,
    rgba(255, 150, 50, 0.12) 45%,
    transparent 70%
  );
  pointer-events: none;
  animation: glow-pulse 2.4s ease-in-out infinite alternate;
}
@keyframes glow-pulse {
  from {
    opacity: 0.85;
  }
  to {
    opacity: 1;
  }
}
/* A thin wisp curling off the wick after the flame is snuffed. */
.smoke-wisp {
  fill: none;
  stroke: rgba(130, 130, 140, 0.55);
  stroke-width: 2.5;
  stroke-linecap: round;
  opacity: 0;
  animation: smoke-rise 2.4s ease-out forwards;
}
.smoke-wisp.s2 {
  animation-delay: 0.35s;
  stroke-width: 2;
}
@keyframes smoke-rise {
  0% {
    opacity: 0;
    transform: translate(0, 6px);
  }
  25% {
    opacity: 0.7;
  }
  60% {
    transform: translate(-4px, -12px);
  }
  100% {
    opacity: 0;
    transform: translate(3px, -26px);
  }
}
</style>
