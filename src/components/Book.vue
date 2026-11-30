<script setup lang="ts">
/**
 * Book.vue — a reusable 3D book.
 * Renders a true 3D book (spine, front/back covers, page edges) that sits
 * on the shelf spine-out and pulls out, turns, and floats when tapped.
 * When pulled out, drag to spin it like the manuscript.
 *
 * Props: title, color, synopsis (back-cover text), dimensions.
 */
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useBonusStore } from '../stores/bonus';
import { useDeviceStore } from '../stores/device';
import WaxSeal from './WaxSeal.vue';

const props = defineProps<{
  title: string;
  color: string;
  synopsis?: string;
  width?: number;   // spine thickness in px
  height?: number;  // book height in px
  interactive?: boolean;
  pulled?: boolean;
  mark?: string;      // front-cover mark (e.g. "G.")
  tagline?: string;   // front-cover tagline
  author?: string;    // front-cover author
  showBonusToggle?: boolean;  // back cover shows bonus toggle instead of synopsis
  front?: boolean;    // pose the book front-cover-forward (for cinematics)
}>();

const emit = defineEmits<{
  (e: 'toggle'): void;
}>();

const bonus = useBonusStore();
const device = useDeviceStore();

/** The Gray Web Solutions book wears the wordmark as its cover (not
    the typed title/tagline/byline) — but only while the site still
    carries its default name. A renamed site falls back to the typed
    cover, and only the GWS book (bonus toggle) ever gets the wordmark. */
const isWordmarkCover = computed(
  () => props.showBonusToggle && props.title === 'Gray Web Solutions',
);

/* Drag-to-spin when pulled, like the manuscript. */
const dragRotY = ref(0);
const dragRotX = ref(0);
const dragging = ref(false);
let dragPointerId: number | null = null;
let dragStartX = 0;
let dragStartY = 0;
let dragLastX = 0;
let dragLastY = 0;
let dragMoved = false;

/* Wheel-to-spin (non-touch only): when the pulled-out book has focus,
   the wheel spins it instead of scrolling the page. */
const bookEl = ref<HTMLElement | null>(null);
const focused = ref(false);

function onWheel(e: WheelEvent) {
  if (device.isTouch || !focused.value || !props.pulled) return;
  e.preventDefault();
  e.stopPropagation();
  dragRotY.value += (e.deltaX + e.deltaY) * 0.25;
}

onMounted(() => {
  // Non-passive so we can preventDefault the page scroll (Lenis).
  bookEl.value?.addEventListener('wheel', onWheel, { passive: false });
});
onUnmounted(() => {
  bookEl.value?.removeEventListener('wheel', onWheel);
});

const innerTransform = computed(() => {
  if (props.front) {
    // Front cover facing the camera, with drag offsets applied.
    return `rotateY(${-90 + dragRotY.value}deg) rotateX(${dragRotX.value}deg)`;
  }
  if (!props.pulled) return '';
  // No vertical lift: the 3D projection is vertically symmetric about the
  // box, so the box center is the visual center (the overlay centers it).
  return `translateZ(180px) rotateY(${-68 + dragRotY.value}deg) rotateX(${dragRotX.value}deg) scale(1.15)`;
});

function onPointerDown(e: PointerEvent) {
  if (!props.interactive) return;
  if (e.pointerType === 'mouse' && e.button !== 0) return;
  dragPointerId = e.pointerId;
  dragStartX = dragLastX = e.clientX;
  dragStartY = dragLastY = e.clientY;
  dragMoved = false;
  dragging.value = false;
}

function onPointerMove(e: PointerEvent) {
  if (e.pointerId !== dragPointerId) return;
  // Spinning only applies once the book is pulled out.
  if (!props.pulled) {
    if (Math.abs(e.clientX - dragStartX) + Math.abs(e.clientY - dragStartY) > 10) {
      dragMoved = true;
    }
    return;
  }
  const dx = e.clientX - dragLastX;
  const dy = e.clientY - dragLastY;
  dragLastX = e.clientX;
  dragLastY = e.clientY;
  if (Math.abs(e.clientX - dragStartX) + Math.abs(e.clientY - dragStartY) > 10) {
    dragMoved = true;
    dragging.value = true;
  }
  if (dragMoved) {
    dragRotY.value += dx * 0.5;
    dragRotX.value = Math.max(-30, Math.min(30, dragRotX.value + dy * 0.3));
  }
}

function onPointerUp(e: PointerEvent) {
  if (e.pointerId !== dragPointerId) return;
  dragPointerId = null;
  dragging.value = false;
  // If it was a tap (not a drag), toggle. Drags leave the book where
  // the user left it, like the manuscript.
  if (!dragMoved && props.interactive) {
    emit('toggle');
  }
}

function onClick(e: Event) {
  // Click is handled by pointerup (to distinguish drag from tap).
  e.preventDefault();
}

/** Keyboard activation for the book (outer is role="button"). */
function onKeyDown(e: KeyboardEvent) {  if (e.key === 'Escape' && focused.value) {
    // Release focus so the wheel scrolls the page again.
    (e.currentTarget as HTMLElement).blur();
    return;
  }
  if (e.key === 'Enter' || e.key === ' ') {
    // Let the inner bonus switch handle its own keypresses.
    if ((e.target as HTMLElement).closest('.book3d-bonus-switch')) return;
    e.preventDefault();
    if (props.interactive) emit('toggle');
  }
}

/** Arrow-key rotation: the same Y axis the drag spins. Exposed so the
    shelf overlay can rotate the selected book from its own keys. */
function rotateBy(deg: number) {
  if (!props.pulled) return;
  dragRotY.value += deg;
}
defineExpose({ rotateBy });
</script>

<template>
  <div
    class="book3d"
    ref="bookEl"
    :class="{ 'is-interactive': interactive, 'is-pulled': pulled, 'is-dragging': dragging }"
    :style="{
      '--bw': (width ?? 46) + 'px',
      '--bh': (height ?? 220) + 'px',
      '--bc': color,
    }"
    role="button"
    tabindex="0"
    :aria-label="title"
    @click="onClick"
    @keydown="onKeyDown"
    @focus="focused = true"
    @blur="focused = false"
    @pointerdown="onPointerDown"
    @pointermove="onPointerMove"
    @pointerup="onPointerUp"
    @pointercancel="onPointerUp"
  >
    <span
      class="book3d-inner"
      aria-hidden="true"
      :style="(pulled || front) ? { transform: innerTransform } : {}"
    >
      <!-- Spine: what you see on the shelf. -->
      <span class="book3d-spine">
        <span class="book3d-spine-label">{{ title }}</span>
      </span>
      <!-- Front cover: the wordmark when it's the GWS book under its
           default name — seal above it, nothing typed. Otherwise the
           typed mark / title / tagline / author. -->
      <span class="book3d-front">
        <template v-if="isWordmarkCover">
          <WaxSeal v-if="showBonusToggle" class="wax-seal--book3d wax-seal--wordmark" />
          <img class="book3d-front-wordmark" src="/img/gws-wordmark-cream.png" alt="Gray Web Solutions" />
        </template>
        <template v-else>
          <span v-if="mark" class="book3d-front-mark">{{ mark }}<WaxSeal v-if="showBonusToggle" class="wax-seal--book3d" /></span>
          <span class="book3d-front-title">{{ title }}</span>
          <span v-if="tagline" class="book3d-front-tag">{{ tagline }}</span>
          <span v-if="author" class="book3d-front-author">{{ author }}</span>
        </template>
      </span>
      <!-- Back cover: synopsis, or bonus toggle for Gray Web Solutions. -->
      <span class="book3d-back">
        <span v-if="showBonusToggle" class="book3d-bonus">
          <span class="book3d-bonus-label">Bonus content</span>
          <button
            type="button"
            class="book3d-bonus-switch"
            :class="{ 'is-on': bonus.enabled }"
            :aria-pressed="bonus.enabled"
            aria-label="Toggle bonus content"
            @click.stop="bonus.enabled = !bonus.enabled"
            @pointerdown.stop
          >
            <span class="book3d-bonus-knob"></span>
          </button>
        </span>
        <span v-else class="book3d-back-text">{{ synopsis }}</span>
      </span>
      <!-- Page edges. -->
      <span class="book3d-pages"></span>
      <span class="book3d-top"></span>
    </span>
  </div>
</template>

<style scoped>
.book3d {
  --bw: 46px;   /* spine thickness */
  --bh: 220px;  /* book height */
  --bd: 150px;  /* book depth (cover width) */
  --bc: #333;   /* cover color */
  position: relative;
  user-select: none;
  -webkit-user-select: none;
  width: var(--bw);
  height: var(--bh);
  padding: 0;
  border: 0;
  background: none;
  perspective: 900px;
  cursor: default;
  /* Horizontal drags spin the book; vertical drags scroll the page. */
  touch-action: pan-y;
  /* Book text is never selectable — drags can't highlight it. */
  user-select: none;
  -webkit-user-select: none;
}
/* Focus ring shows on any focus (mouse or keyboard): focus puts the
   wheel in spin mode, so the mode must be visible. */
.book3d:focus {
  outline: 2px solid rgba(255, 196, 110, 0.55);
  outline-offset: 8px;
  border-radius: 4px;
}
.book3d.is-interactive {
  cursor: pointer;
}
/* Pulled out: break out of the shelf row, center, and come forward. */
.book3d.is-pulled {
  position: absolute;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%);
  z-index: 10;
  /* Float the whole book as a rigid unit (outer, not the 3D inner). */
  animation: book-float 3.2s ease-in-out infinite 0.9s;
}
@keyframes book-float {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(-14px); }
}
/* The 3D book itself. */
.book3d-inner {
  position: absolute;
  inset: 0;
  transform-style: preserve-3d;
  transition: transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
}
/* While dragging, the transform is driven by the pointer — no transition. */
.book3d.is-dragging .book3d-inner {
  transition: none;
}
/* Pulled out: transform is set inline (drag-to-spin). Base pose is
   translateZ(180px) rotateY(-68deg) scale(1.15), vertically centered on the box. */
/* All faces. */
.book3d-spine,
.book3d-front,
.book3d-back,
.book3d-pages,
.book3d-top {
  position: absolute;
  backface-visibility: hidden;
  box-sizing: border-box;
}
/* Spine: faces the viewer on the shelf. */
.book3d-spine {
  inset: 0;
  transform: translateZ(calc(var(--bd) / 2));
  background: linear-gradient(90deg, rgba(0,0,0,0.35), rgba(255,255,255,0.08) 20%, rgba(0,0,0,0.35)), var(--bc);
  border: 1px solid rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.book3d-spine-label {
  writing-mode: vertical-rl;
  font-family: var(--serif);
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  /* Same cream as the cover wordmark, so cover and spine agree. */
  color: #faf6ec;
  text-transform: uppercase;
  white-space: nowrap;
  max-height: 90%;
  overflow: hidden;
  text-overflow: ellipsis;
}
/* Front cover: to the right of the spine. */
.book3d-front {
  width: var(--bd);
  height: var(--bh);
  left: 50%;
  margin-left: calc(var(--bd) / -2);
  transform: rotateY(90deg) translateZ(calc(var(--bw) / 2));
  background: linear-gradient(145deg, rgba(0,0,0,0.25), rgba(0,0,0,0.45)), var(--bc);
  border: 1px solid rgba(232, 205, 150, 0.25);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 1.2rem;
  text-align: center;
}
.book3d-front-mark {
  font-family: var(--serif);
  font-size: 2.2rem;
  font-weight: 700;
  color: rgba(232, 205, 150, 0.95);
  line-height: 1;
  position: relative;
}
/* Wax seal pressed over the G. on the Gray Web Solutions book (bonus on). */
.wax-seal--book3d {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 4.2rem;
  margin: 0;
  transform: translate(-50%, -52%) rotate(-7deg);
  animation-name: seal-press-book3d;
  z-index: 2;
}
@keyframes seal-press-book3d {
  from {
    transform: translate(-50%, -52%) rotate(-7deg) scale(1.45);
    opacity: 0;
  }
  to {
    transform: translate(-50%, -52%) rotate(-7deg) scale(1);
    opacity: 1;
  }
}
@media (prefers-reduced-motion: reduce) {
  .wax-seal--book3d {
    animation: none;
  }
}
/* Wordmark cover: the seal sits in flow above the wordmark (not
   pressed over a mark), and the wordmark is the whole cover. */
.wax-seal--wordmark {
  position: static;
  width: 3.6rem;
  margin: 0 0 0.6rem;
  transform: rotate(-7deg);
  animation: none;
  flex: none;
}
.book3d-front-wordmark {
  width: min(76%, 200px);
  height: auto;
  display: block;
  flex: none;
}
.book3d-front-title {
  font-family: var(--serif);
  font-size: 1.3rem;
  font-weight: 600;
  color: rgba(232, 205, 150, 0.95);
  line-height: 1.3;
}
.book3d-front-tag {
  font-family: var(--serif);
  font-style: italic;
  font-size: 0.85rem;
  color: rgba(232, 205, 150, 0.7);
  line-height: 1.4;
}
.book3d-front-author {
  font-family: var(--serif);
  font-size: 0.8rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: rgba(232, 205, 150, 0.6);
}
/* Back cover: to the left of the spine. */
.book3d-back {
  width: var(--bd);
  height: var(--bh);
  left: 50%;
  margin-left: calc(var(--bd) / -2);
  transform: rotateY(-90deg) translateZ(calc(var(--bw) / 2));
  background: linear-gradient(145deg, rgba(0,0,0,0.35), rgba(0,0,0,0.55)), var(--bc);
  border: 1px solid rgba(232, 205, 150, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.2rem;
  text-align: center;
}
.book3d-back-text {
  font-family: var(--serif);
  font-style: italic;
  font-size: 0.9rem;
  color: rgba(232, 205, 150, 0.85);
  line-height: 1.5;
}
/* Bonus toggle on the Gray Web Solutions back cover. */
.book3d-bonus {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
}
.book3d-bonus-label {
  font-family: var(--serif);
  font-size: 0.85rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: rgba(232, 205, 150, 0.85);
}
.book3d-bonus-switch {
  width: 56px;
  height: 30px;
  border-radius: 15px;
  border: 1px solid rgba(232, 205, 150, 0.4);
  background: rgba(0, 0, 0, 0.5);
  position: relative;
  cursor: pointer;
  padding: 0;
  transition: background 0.25s ease;
}
.book3d-bonus-switch.is-on {
  background: rgba(47, 107, 255, 0.6);
}
.book3d-bonus-knob {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: rgba(232, 205, 150, 0.9);
  transition: transform 0.25s ease;
}
.book3d-bonus-switch.is-on .book3d-bonus-knob {
  transform: translateX(26px);
}
/* Page block: the fore-edge (opposite the spine). */
.book3d-pages {
  width: var(--bw);
  height: var(--bh);
  left: 0;
  top: 0;
  transform: rotateY(180deg) translateZ(calc(var(--bd) / 2));
  background: repeating-linear-gradient(
    90deg,
    #e8dcc0 0px,
    #e8dcc0 2px,
    #d4c4a0 3px
  );
  border: 1px solid rgba(0, 0, 0, 0.3);
}
/* Top edge. */
.book3d-top {
  width: var(--bw);
  height: var(--bd);
  left: 0;
  top: 50%;
  margin-top: calc(var(--bd) / -2);
  transform: rotateX(90deg) translateZ(calc(var(--bh) / 2));
  background: #e8dcc0;
  border: 1px solid rgba(0, 0, 0, 0.3);
}
/* Gentle float when pulled is handled on the outer (.is-pulled) so the
   3D inner keeps all faces rigid. */
</style>
