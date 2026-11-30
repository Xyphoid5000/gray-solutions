<!--
  Wax stamp: the seal of approval, applied live — the way it really
  happens, seen from above. Red wax drips onto the page and settles
  into a blob; a stamper (seen from the top, a metal disc with a
  wooden knob) swoops down onto the blob, growing as it nears the
  page, presses, and lifts away, leaving the seal behind. Reusable
  anywhere a piece of work gets sealed — the binding, the end of the
  book, a featured project opening, a sent form. Pass :play="true"
  when the moment arrives; the component does the rest. Reduced
  motion shows the seal statically, no drip, no stamper. The size
  clamps down on narrow screens so it never overwhelms a phone page.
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
const shadowEl = ref<HTMLElement | null>(null);
const sealEl = ref<HTMLElement | null>(null);
let tl: gsap.core.Timeline | null = null;
let played = false;

function setParked() {
  if (dropEl.value) gsap.set(dropEl.value, { y: -70, scaleX: 1, scaleY: 1, opacity: 0 });
  if (blobEl.value) gsap.set(blobEl.value, { scale: 0.3, opacity: 0 });
  if (stamperEl.value)
    gsap.set(stamperEl.value, { xPercent: -50, yPercent: -50, scale: 0.45, opacity: 0 });
  if (shadowEl.value) gsap.set(shadowEl.value, { xPercent: -50, yPercent: -50, scale: 0.6, opacity: 0 });
  if (sealEl.value) gsap.set(sealEl.value, { scale: 1.15, rotation: -7, opacity: 0 });
}

/**
 * The stamp, beat by beat, from above:
 * 1. red wax drips down and settles into a blob;
 * 2. the stamper swoops down onto the blob — growing as it nears the
 *    page, the way a thing does when it comes toward you — presses,
 *    and lifts away;
 * 3. the seal is left behind where the stamper pressed.
 */
function stamp() {
  if (!dropEl.value || !blobEl.value || !stamperEl.value || !shadowEl.value || !sealEl.value || played) return;
  played = true;
  if (motionReduced()) {
    gsap.set([dropEl.value, blobEl.value, stamperEl.value, shadowEl.value], { opacity: 0 });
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
    // 2. The stamper swoops down from above: it grows as it nears the
    // page, its shadow swelling with it, then presses the blob.
    .to(stamperEl.value, { opacity: 1, duration: 0.15 }, 0.95)
    .to(stamperEl.value, { scale: 1, duration: 0.6, ease: 'power3.in' }, 0.95)
    .to(shadowEl.value, { opacity: 0.55, scale: 1, duration: 0.6, ease: 'power3.in' }, 0.95)
    .to(blobEl.value, { scaleY: 0.88, duration: 0.12, ease: 'power2.in' }, 1.55)
    .to(stamperEl.value, { scale: 1.04, duration: 0.12, ease: 'power2.in' }, 1.55)
    .to(blobEl.value, { scaleY: 1, duration: 0.2, ease: 'power2.out' }, 1.67)
    .to(stamperEl.value, { scale: 1, duration: 0.2, ease: 'power2.out' }, 1.67)
    // 3. The stamper lifts away, shrinking as it recedes, leaving the
    // seal behind.
    .to(stamperEl.value, { scale: 0.45, duration: 0.55, ease: 'power2.out' }, 1.8)
    .to(stamperEl.value, { opacity: 0, duration: 0.25 }, 2.05)
    .to(shadowEl.value, { opacity: 0, scale: 0.6, duration: 0.55, ease: 'power2.out' }, 1.8)
    .to(sealEl.value, { opacity: 1, scale: 1, duration: 0.4, ease: 'back.out(1.4)' }, 1.85)
    .to(blobEl.value, { opacity: 0, duration: 0.3 }, 1.85);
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
      <div ref="shadowEl" class="wax-stamp-shadow"></div>
      <div ref="stamperEl" class="wax-stamp-stamper">
        <div class="stamper-disc"></div>
        <div class="stamper-knob"></div>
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
/* The stamper's shadow on the page: it swells and darkens as the
   stamper nears, and fades as it lifts away. */
.wax-stamp-shadow {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 88%;
  height: 88%;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(20, 5, 2, 0.5) 0%, rgba(20, 5, 2, 0.18) 55%, transparent 72%);
  z-index: 1;
}
/* The stamper, seen from directly above: a metal disc (the face)
   with the wooden handle's round top in the middle. It does not
   slide down the page — it grows as it comes toward you, presses,
   and shrinks away. Centered with xPercent/yPercent in GSAP. */
.wax-stamp-stamper {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 94%;
  height: 94%;
  z-index: 2;
}
.stamper-disc {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: radial-gradient(circle at 38% 32%, #e8ebef 0%, #b9bec6 38%, #7c818a 68%, #4c5058 100%);
  box-shadow:
    inset 0 2px 4px rgba(255, 255, 255, 0.7),
    inset 0 -3px 6px rgba(0, 0, 0, 0.45),
    0 4px 10px rgba(0, 0, 0, 0.45);
}
.stamper-knob {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 52%;
  height: 52%;
  transform: translate(-50%, -50%);
  border-radius: 50%;
  background: radial-gradient(circle at 38% 30%, #a4713d 0%, #7a4a28 45%, #4a2c17 100%);
  box-shadow:
    inset 0 2px 4px rgba(255, 220, 180, 0.4),
    inset 0 -2px 5px rgba(0, 0, 0, 0.5),
    0 2px 5px rgba(0, 0, 0, 0.4);
}
.wax-stamp-seal {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 4px 6px rgba(60, 8, 2, 0.4));
}
</style>
