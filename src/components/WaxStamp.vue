<!--
  Wax stamp: the seal of approval, applied live. A wax droplet falls and
  splats, then the seal slams down on it and presses in with a bounce,
  settling at a slight tilt. Reusable anywhere a piece of work gets
  sealed — the end of the book, a featured project opening, a sent
  form. Pass :play="true" when the moment arrives; the component does
  the rest. Reduced motion shows the seal statically, no drip or press.
-->
<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch } from 'vue';
import { gsap } from 'gsap';
import { motionReduced } from '../utils/a11y';

const props = withDefaults(
  defineProps<{
    /** Flip to true when the seal should be applied. */
    play?: boolean;
    /** Seal diameter in px. */
    size?: number;
    /** Optional caption under the seal. */
    label?: string;
  }>(),
  { play: false, size: 120, label: '' },
);

const dropEl = ref<HTMLElement | null>(null);
const sealEl = ref<HTMLElement | null>(null);
const ringEl = ref<HTMLElement | null>(null);
let tl: gsap.core.Timeline | null = null;
let played = false;

function setParked() {
  if (dropEl.value) gsap.set(dropEl.value, { y: -70, scaleX: 1, scaleY: 1, opacity: 0 });
  if (sealEl.value) gsap.set(sealEl.value, { y: -80, scale: 1.3, rotation: -7, opacity: 0 });
  if (ringEl.value) gsap.set(ringEl.value, { scale: 0.6, opacity: 0 });
}

/** The stamp: wax drips and splats, the seal slams down and presses in. */
function stamp() {
  if (!dropEl.value || !sealEl.value || played) return;
  played = true;
  if (motionReduced()) {
    gsap.set([dropEl.value], { opacity: 0 });
    gsap.set(sealEl.value, { y: 0, scale: 1, rotation: -7, opacity: 1 });
    return;
  }
  tl?.kill();
  setParked();
  tl = gsap.timeline();
  // 1. The wax droplet falls, stretching as it drops.
  tl.to(dropEl.value, { opacity: 1, duration: 0.1 }, 0)
    .to(dropEl.value, { y: 0, scaleY: 1.5, duration: 0.45, ease: 'power2.in' }, 0)
    // 2. It splats into a pool and fades.
    .to(dropEl.value, { scaleX: 1.9, scaleY: 0.25, duration: 0.18, ease: 'power2.out' }, 0.45)
    .to(dropEl.value, { opacity: 0, duration: 0.15 }, 0.5)
    // 3. The seal slams down onto the splat and presses in with a bounce.
    .to(sealEl.value, { opacity: 1, duration: 0.08 }, 0.55)
    .to(sealEl.value, { y: 0, scale: 1, duration: 0.32, ease: 'bounce.out' }, 0.55)
    // 4. A faint ring pulses out from the press.
    .to(ringEl.value, { opacity: 0.5, scale: 1, duration: 0.3, ease: 'power2.out' }, 0.62)
    .to(ringEl.value, { opacity: 0, scale: 1.35, duration: 0.45, ease: 'power2.out' }, 0.75);
}

watch(
  () => props.play,
  (on) => {
    if (on) stamp();
  },
);

onMounted(() => {
  setParked();
  if (props.play) {
    // Let the page settle before the wax falls.
    window.setTimeout(stamp, 350);
  }
});

onUnmounted(() => {
  tl?.kill();
  tl = null;
});
</script>

<template>
  <div class="wax-stamp" :style="{ '--stamp-size': `${size}px` }" aria-hidden="true">
    <div class="wax-stamp-stage">
      <div ref="dropEl" class="wax-stamp-drop"></div>
      <div ref="ringEl" class="wax-stamp-ring"></div>
      <img ref="sealEl" class="wax-stamp-seal" src="/img/gws-seal.png" alt="" />
    </div>
    <p v-if="label" class="wax-stamp-label">{{ label }}</p>
  </div>
</template>

<style scoped>
.wax-stamp {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  pointer-events: none;
}
.wax-stamp-stage {
  position: relative;
  width: var(--stamp-size);
  height: var(--stamp-size);
}
.wax-stamp-drop {
  position: absolute;
  left: 50%;
  top: 0;
  width: calc(var(--stamp-size) * 0.16);
  height: calc(var(--stamp-size) * 0.22);
  margin-left: calc(var(--stamp-size) * -0.08);
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
  background: radial-gradient(circle at 35% 30%, #f2492f, #c22a14 55%, #7d130a);
  transform-origin: center bottom;
}
.wax-stamp-ring {
  position: absolute;
  inset: 6%;
  border-radius: 50%;
  border: 2px solid rgba(122, 24, 25, 0.55);
}
.wax-stamp-seal {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 4px 6px rgba(60, 8, 2, 0.4));
}
.wax-stamp-label {
  margin: 0;
  font-family: var(--serif);
  font-style: italic;
  font-size: 0.9rem;
  color: var(--muted);
}
</style>
