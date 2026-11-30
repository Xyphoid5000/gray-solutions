<!--
  Wax stamp: the seal of approval, applied live — the way it really
  happens. Red wax drips onto the page and settles into a blob; a
  physical stamper presses down on the blob and lifts away, leaving
  the seal behind. Reusable anywhere a piece of work gets sealed —
  the binding, the end of the book, a featured project opening, a
  sent form. Pass :play="true" when the moment arrives; the component
  does the rest. Reduced motion shows the seal statically, no drip,
  no stamper. The size clamps down on narrow screens so it never
  overwhelms a phone page.
-->
<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch } from 'vue';
import { gsap } from 'gsap';
import { motionReduced } from '../utils/a11y';

const props = withDefaults(
  defineProps<{
    /** Flip to true when the seal should be applied. */
    play?: boolean;
    /** Seal diameter in px (desktop); clamps down on narrow screens. */
    size?: number;
  }>(),
  { play: false, size: 110 },
);

const dropEl = ref<HTMLElement | null>(null);
const blobEl = ref<HTMLElement | null>(null);
const stamperEl = ref<HTMLElement | null>(null);
const sealEl = ref<HTMLElement | null>(null);
let tl: gsap.core.Timeline | null = null;
let played = false;

function setParked() {
  if (dropEl.value) gsap.set(dropEl.value, { y: -70, scaleX: 1, scaleY: 1, opacity: 0 });
  if (blobEl.value) gsap.set(blobEl.value, { scale: 0.3, opacity: 0 });
  if (stamperEl.value) gsap.set(stamperEl.value, { y: '-110%', opacity: 0 });
  if (sealEl.value) gsap.set(sealEl.value, { scale: 1.15, rotation: -7, opacity: 0 });
}

/**
 * The stamp, beat by beat:
 * 1. red wax drips down and settles into a blob;
 * 2. a physical stamper presses down on the blob and lifts away;
 * 3. the seal is left behind where the stamper pressed.
 */
function stamp() {
  if (!dropEl.value || !blobEl.value || !stamperEl.value || !sealEl.value || played) return;
  played = true;
  if (motionReduced()) {
    gsap.set([dropEl.value, blobEl.value, stamperEl.value], { opacity: 0 });
    gsap.set(sealEl.value, { scale: 1, rotation: -7, opacity: 1 });
    return;
  }
  tl?.kill();
  setParked();
  tl = gsap.timeline();
  // 1. The wax droplet falls, stretching as it drops, then splats.
  tl.to(dropEl.value, { opacity: 1, duration: 0.1 }, 0)
    .to(dropEl.value, { y: 0, scaleY: 1.5, duration: 0.45, ease: 'power2.in' }, 0)
    .to(dropEl.value, { scaleX: 1.9, scaleY: 0.25, duration: 0.15, ease: 'power2.out' }, 0.45)
    .to(dropEl.value, { opacity: 0, duration: 0.12 }, 0.5)
    // The blob settles where the wax landed and stays.
    .to(blobEl.value, { opacity: 1, scale: 1, duration: 0.35, ease: 'back.out(1.6)' }, 0.45)
    // 2. The stamper drops in from above and presses the blob.
    .to(stamperEl.value, { opacity: 1, duration: 0.12 }, 0.95)
    .to(stamperEl.value, { y: '0%', duration: 0.5, ease: 'power2.in' }, 0.95)
    .to(blobEl.value, { scaleY: 0.88, duration: 0.12, ease: 'power2.in' }, 1.45)
    .to(blobEl.value, { scaleY: 1, duration: 0.2, ease: 'power2.out' }, 1.57)
    // 3. The stamper lifts away, leaving the seal behind.
    .to(stamperEl.value, { y: '-110%', duration: 0.55, ease: 'power2.out' }, 1.7)
    .to(stamperEl.value, { opacity: 0, duration: 0.25 }, 1.95)
    .to(sealEl.value, { opacity: 1, scale: 1, duration: 0.4, ease: 'back.out(1.4)' }, 1.75)
    .to(blobEl.value, { opacity: 0, duration: 0.3 }, 1.75);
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
  <div
    class="wax-stamp"
    :style="{ '--stamp-size': `clamp(56px, 20vw, ${size}px)` }"
    aria-hidden="true"
  >
    <div class="wax-stamp-stage">
      <div ref="blobEl" class="wax-stamp-blob"></div>
      <div ref="dropEl" class="wax-stamp-drop"></div>
      <div ref="stamperEl" class="wax-stamp-stamper">
        <div class="stamper-handle"></div>
        <div class="stamper-base"></div>
      </div>
      <img ref="sealEl" class="wax-stamp-seal" src="/img/gws-seal.png" alt="" />
    </div>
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
/* The wax pool: an irregular blob of red wax, settled on the page.
   Centered with inset/margin (not a translate) so GSAP's scale
   never fights the centering. */
.wax-stamp-blob {
  position: absolute;
  inset: 0;
  margin: auto;
  width: 72%;
  height: 72%;
  border-radius: 48% 52% 55% 45% / 52% 46% 54% 48%;
  background: radial-gradient(circle at 35% 30%, #f2492f, #c22a14 55%, #7d130a);
  box-shadow:
    inset 0 2px 6px rgba(255, 180, 150, 0.45),
    inset 0 -3px 8px rgba(60, 5, 0, 0.5),
    0 3px 8px rgba(60, 8, 2, 0.35);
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
/* The physical stamper: a turned-wood handle over a flat metal face.
   It drops from above the stage, presses the blob, and lifts away.
   Parked above the stage; at rest its face sits on the blob (the
   stage's center), handle rising above the seal. */
.wax-stamp-stamper {
  position: absolute;
  left: 50%;
  top: -25%;
  width: 78%;
  height: 75%;
  margin-left: -39%;
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 2;
}
.stamper-handle {
  width: 24%;
  height: 62%;
  border-radius: 999px 999px 6px 6px;
  background: linear-gradient(90deg, #4a2c17 0%, #7a4a28 45%, #4a2c17 100%);
  box-shadow:
    inset 0 2px 3px rgba(255, 220, 180, 0.35),
    0 2px 4px rgba(0, 0, 0, 0.35);
}
.stamper-base {
  width: 100%;
  height: 20%;
  margin-top: -2%;
  border-radius: 10px;
  background: linear-gradient(180deg, #8a8f96 0%, #5c6167 45%, #3a3e43 100%);
  box-shadow:
    inset 0 2px 3px rgba(255, 255, 255, 0.45),
    inset 0 -2px 4px rgba(0, 0, 0, 0.5),
    0 3px 6px rgba(0, 0, 0, 0.4);
}
.wax-stamp-seal {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 4px 6px rgba(60, 8, 2, 0.4));
}
</style>
