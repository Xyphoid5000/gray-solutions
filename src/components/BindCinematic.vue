<script setup lang="ts">
import { computed, ref } from 'vue';
import { gsap } from 'gsap';
import { chapters } from '../lib/chapters';
import Bookshelf from './Bookshelf.vue';
import DeskClutter from './DeskClutter.vue';
import DeskPencil from './DeskPencil.vue';
import DeskCandle from './DeskCandle.vue';
import DeskPhone from './DeskPhone.vue';
import FirstDraft from './FirstDraft.vue';
import RemoteControl from './RemoteControl.vue';
import WaxStamp from './WaxStamp.vue';
import { useSettingsStore } from '../stores/settings';

defineProps<{ bonusContent?: boolean }>();

const settings = useSettingsStore();

const emit = defineEmits<{
  done: [];
  /** Fired at full black so the home page can swap in the finished book. */
  blackout: [];
  /** Fired when the shelf beat starts so the home page (and its real
   * bookshelf) can be mounted behind the cinematic. */
  shelf: [];
}>();

const overlay = ref<HTMLElement | null>(null);
const backdrop = ref<HTMLElement | null>(null);
const shelfClone = ref<HTMLElement | null>(null);
const stack = ref<HTMLElement | null>(null);
const coverEl = ref<HTMLElement | null>(null);
const book3d = ref<HTMLElement | null>(null);
const flatSpine = ref<HTMLElement | null>(null);
const msCover = ref<HTMLElement | null>(null);
const veil = ref<HTMLElement | null>(null);
const playing = ref(false);
/** Flipped once the cover is sealed — the wax stamp then seals the
    bound book's cover before it lifts off the desk. */
const stampPlay = ref(false);
/** The wordmark cover only renders for the default name; a renamed
    site falls back to the typed cover. */
const isDefaultName = computed(() => settings.siteName === 'Gray Web Solutions');

let tl: gsap.core.Timeline | null = null;

/** Restore the overlay to its resting state and hand off. */
function finish() {
  const ov = overlay.value;
  stampPlay.value = false;
  if (ov) gsap.set(ov, { display: 'none', opacity: 0 });
  if (stack.value) {
    stack.value.innerHTML = '';
    gsap.set(stack.value, { clearProps: 'all' });
  }
  if (coverEl.value)
    gsap.set(coverEl.value, { clearProps: 'all', display: 'none', opacity: 0 });
  if (book3d.value)
    gsap.set(book3d.value, { clearProps: 'all', display: 'none', opacity: 0 });
  if (msCover.value)
    gsap.set(msCover.value, { clearProps: 'all', display: 'none', opacity: 0 });
  if (backdrop.value) gsap.set(backdrop.value, { opacity: 1 });
  if (veil.value) gsap.set(veil.value, { opacity: 0 });
  playing.value = false;
  tl = null;
  emit('done');
}

/** Skip to the finished book. */
function skip() {
  if (tl) tl.progress(1);
}

/**
 * The binding, beat by beat (no hands — everything moves on its own):
 * 1. page 5 drops into the pile with a bounce;
 * 2. the pages fan out and shuffle themselves into order, chapter 1 on top;
 * 3. the stamped MANUSCRIPT cover drops onto the stack, then gets thrown
 *    off to the side, leaving chapter 1;
 * 4. the dark cover drops from above and the pages tuck inside;
 * 5. the title is written on;
 * 6. the finished book rises as a 3D object; the dark backdrop dissolves
 *    to reveal the home page's real bookshelf, and the book files itself
 *    into its waiting slot, staying as the 3D model;
 * 7. fade straight into the home page with the finished book.
 *
 * App tosses the open page into the pile before calling start(), so
 * page 5 is always the real page, never a stand-in.
 */
function start() {
  const ov = overlay.value;
  const st = stack.value;
  const cv = coverEl.value;
  const b3d = book3d.value;
  const msc = msCover.value;
  const vl = veil.value;
  if (!ov || !st || !cv || !b3d || !msc || !vl) return;
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)')
    .matches;
  if (reduced) {
    // No animation: mark it bound and hand off, same end state.
    emit('blackout');
    emit('done');
    return;
  }

  const vw = window.innerWidth;
  const vh = window.innerHeight;
  const cx = vw / 2;
  const cy = vh / 2;

  // Reset. Centering is pinned explicitly (xPercent/yPercent) rather
  // than trusting the CSS transform parse. The stack starts centered —
  // nothing to drag in from the pile anymore.
  gsap.set(ov, { display: 'block', opacity: 0 });
  gsap.set(cv, {
    display: 'none',
    opacity: 0,
    x: 0,
    y: 0,
    xPercent: -50,
    yPercent: -50,
    scale: 1,
    rotation: 0,
  });
  gsap.set(b3d, {
    display: 'none',
    opacity: 0,
    x: 0,
    y: 0,
    xPercent: -50,
    yPercent: -50,
    scale: 1,
    rotationY: 18,
    transformPerspective: 900,
  });
  gsap.set(msc, {
    display: 'flex',
    opacity: 1,
    x: 0,
    y: 0,
    xPercent: 0,
    yPercent: 0,
    scale: 1,
    rotation: 0,
  });
  gsap.set(st, {
    display: 'block',
    opacity: 1,
    x: 0,
    y: 0,
    xPercent: -50,
    yPercent: -50,
    scaleY: 1,
  });
  gsap.set(vl, { opacity: 0 });
  stampPlay.value = false;
  st.innerHTML = '';
  playing.value = true;

  // The stack, bottom to top: chapters 1-5. Clones from the real pile
  // where present; numbered blanks stand in for the rest. Page 5 is
  // real — App tossed the open page into the pile before start().
  // The stamped MANUSCRIPT cover is its own element (msCover) and sits
  // in front of the stack, facing the viewer.
  // Build six pages: the five chapters plus the stamped MANUSCRIPT page.
  // All six fan and shuffle together; the manuscript ends on top, then
  // gets thrown, leaving chapter 1 for the binding.
  const chCards: HTMLElement[] = [];
  for (let i = 0; i < 5; i++) {
    const ch = chapters[i];
    const card = document.createElement('div');
    card.className = 'bind-page';
    card.setAttribute('aria-hidden', 'true');
    const num = document.createElement('span');
    num.className = 'bind-num';
    num.textContent = String(ch.num);
    card.appendChild(num);
    const label = document.createElement('span');
    label.className = 'bind-label';
    label.textContent = ch.label;
    card.appendChild(label);
    chCards.push(card);
  }
  // The manuscript stamped page is the sixth card.
  const mscCard = msCover.value!;
  mscCard.classList.add('bind-page');
  chCards.push(mscCard);
  // Initial stack: manuscript at the bottom, chapters 1-5 on top.
  // Page 5 (chCards[4]) drops in from above; the shuffle will bring
  // the manuscript to the top.
  [chCards[5], ...chCards.slice(0, 5)].forEach((c) => st.appendChild(c));
  const allCards = [...st.children] as HTMLElement[];
  allCards.forEach((c) =>
    gsap.set(c, {
      position: 'absolute',
      inset: '0',
      x: 0,
      y: 0,
      rotation: 0,
      scale: 1,
      opacity: 1,
    }),
  );

  tl = gsap.timeline({ onComplete: finish });
  const T = tl as gsap.core.Timeline;

  // Beat 1 — the overlay rises; page 5 drops into the stack with a
  // bounce you can't miss.
  T.to(ov, { opacity: 1, duration: 0.5 }, 0);
  const ch5 = chCards[4];
  T.fromTo(
    ch5,
    { y: -vh * 0.7, opacity: 0, rotation: -10 },
    { y: 0, opacity: 1, rotation: 0, duration: 0.7, ease: 'power2.in' },
    0.45,
  );
  // Landing bounce and settle — page five has arrived.
  T.to(ch5, { y: -22, duration: 0.18, ease: 'power2.out' }, 1.17);
  T.to(ch5, { y: 0, duration: 0.34, ease: 'bounce.out' }, 1.35);
  const b1 = 1.78;

  // Beat 2 — the pages fan out and shuffle themselves into order,
  // chapter 1 ending on top.
  const fanAt = b1 + 0.3;
  const fanStep = Math.min(46, ((vw * 0.92 - 220) / 2) / 2);
  chCards.forEach((c, k) => {
    const spread = (k - 2.5) * fanStep;
    T.to(
      c,
      { x: spread, rotation: spread * 0.06, duration: 0.5, ease: 'power2.out' },
      fanAt + k * 0.04,
    );
  });
  const shuffleAt = fanAt + 0.75;
  T.call(
    () => {
      // Final order bottom->top: 5,4,3,2,1, manuscript on top.
      [...chCards.slice(0, 5).reverse(), chCards[5]].forEach((c) =>
        st.appendChild(c),
      );
    },
    [],
    shuffleAt,
  );
  chCards.forEach((c, k) => {
    T.to(
      c,
      { y: -90, duration: 0.22, ease: 'power2.out' },
      shuffleAt + k * 0.07,
    );
    T.to(
      c,
      { y: 0, x: 0, rotation: 0, duration: 0.42, ease: 'power2.inOut' },
      shuffleAt + k * 0.07 + 0.22,
    );
  });
  const b2 = shuffleAt + 6 * 0.07 + 0.64 + 0.15;

  // Beat 3 — the manuscript (6th card, on top after the shuffle) is thrown
  // off to the side, leaving chapter 1 on top.
  const throwAt = b2 + 0.2;
  T.to(
    msc,
    {
      x: vw * 0.8,
      y: -vh * 0.25,
      rotation: 26,
      opacity: 0,
      duration: 0.7,
      ease: 'power2.in',
    },
    throwAt,
  );
  T.set(msc, { display: 'none' }, throwAt + 0.75);
  const b3 = throwAt + 0.8;

  // Beat 4 — the dark cover drops from above, dead-center, and seals
  // over the pages; the pages tuck inside.
  const dropAt = b3 + 0.15;
  // Pin the stack dead-center under the falling cover.
  T.set(st, { x: 0, y: 0, xPercent: -50, yPercent: -50 }, dropAt);
  T.set(
    cv,
    {
      display: 'flex',
      opacity: 1,
      x: 0,
      y: -(vh + 260),
      xPercent: -50,
      yPercent: -50,
      scale: 1,
      rotation: 0,
    },
    dropAt,
  );
  T.to(cv, { y: 0, duration: 1.05, ease: 'power2.out' }, dropAt);
  // Landing squash — the cover seals shut over the pages.
  T.to(
    cv,
    { scaleY: 0.92, scaleX: 1.03, duration: 0.14, ease: 'power2.in' },
    dropAt + 1.05,
  );
  T.to(
    cv,
    { scaleY: 1, scaleX: 1, duration: 0.45, ease: 'elastic.out(1, 0.55)' },
    dropAt + 1.19,
  );
  const tuckAt = dropAt + 1.05;
  chCards.slice(0, 5).forEach((c, k) => {
    T.to(
      c,
      { y: -30, scale: 0.78, opacity: 0, duration: 0.4, ease: 'power2.in' },
      tuckAt + k * 0.03,
    );
  });
  T.set(st, { display: 'none' }, tuckAt + 0.55);
  const b4 = tuckAt + 1.0;

  // Beat 5 — the cover is already dressed (wordmark, or the typed
  // title for a renamed site). No typing: the cover just settles
  // for a beat before the seal.
  const b5 = b4 + 0.75;

  // Beat 5b — the seal: wax drips onto the cover, a stamper presses
  // it and lifts away, leaving the seal on the bound book.
  const stampAt = b5 + 0.15;
  T.call(
    () => {
      stampPlay.value = true;
    },
    [],
    stampAt,
  );
  const b5b = stampAt + 2.3;

  // Beat 6a — the flat cover becomes a real 3D book and lifts itself
  // off the desk. The book turns to show its thickness — the 3D
  // moment reads clearly.
  const grabAt = b5b + 0.15;
  T.to(cv, { opacity: 0, duration: 0.25, ease: 'power1.in' }, grabAt);
  T.set(cv, { display: 'none' }, grabAt + 0.3);
  T.set(b3d, { display: 'block' }, grabAt);
  T.to(b3d, { opacity: 1, duration: 0.25, ease: 'power1.in' }, grabAt);
  // Turn to show it's a real object with thickness.
  T.to(b3d, { rotationY: -38, duration: 0.55, ease: 'power2.out' }, grabAt + 0.25);
  T.to(b3d, { rotationY: -18, duration: 0.45, ease: 'power2.inOut' }, grabAt + 0.8);
  // Lift off the desk.
  T.to(b3d, { y: '-=46', duration: 0.5, ease: 'power2.out' }, grabAt + 0.2);
  const b6 = grabAt + 1.3;

  // Beat 6b — the desk fades, revealing the home page's
  // real bookshelf behind the cinematic while the book hovers, waiting.
  // App mounts the home page on the 'shelf' emit.
  const bd = backdrop.value!;
  T.call(() => emit('shelf'), [], b6);
  T.to(bd, { opacity: 0, duration: 1.1, ease: 'power2.inOut' }, b6 + 0.15);
  const b7 = b6 + 1.35;

  // Beat 6c — the book flies itself to the home page shelf's slot,
  // turns so the spine faces the reader, and files itself among the
  // classics as the 3D model. The slot is measured live, once the
  // home page has settled.
  T.call(
    () => {
      const slot = shelfClone.value?.querySelector(
        '[data-bind-slot]',
      ) as HTMLElement | null;
      let dx = 0;
      let dy = 0;
      let s = 0.7;
      if (slot) {
        const r = slot.getBoundingClientRect();
        dx = r.left + r.width / 2 - cx;
        dy = r.top + r.height / 2 - cy;
        // The flat spine is 230px tall, like the slot — scale to fill it.
        s = Math.min(1, (r.height - 10) / 230);
      }
      const file = gsap.timeline();
      const spine = flatSpine.value!;
      gsap.set(spine, {
        display: 'none',
        opacity: 0,
        x: 0,
        y: 0,
        xPercent: -50,
        yPercent: -50,
        scale: 1,
      });
      // Fly to the front of the slot as the 3D book.
      file.to(b3d, { x: dx, y: dy, duration: 1.0, ease: 'power2.inOut' }, 0);
      // Turn fully sideways.
      file.to(b3d, { rotationY: 90, duration: 0.7, ease: 'power2.inOut' }, 0.9);
      // After the turn: go 2D again — crossfade to the flat spine at the
      // same spot, then scale it down to fit the gap.
      file.to(b3d, { opacity: 0, duration: 0.25, ease: 'power1.in' }, 1.6);
      file.set(b3d, { display: 'none' }, 1.9);
      file.set(spine, { display: 'flex', x: dx, y: dy }, 1.6);
      file.to(spine, { opacity: 1, duration: 0.25, ease: 'power1.out' }, 1.6);
      file.to(
        spine,
        { scale: s, duration: 0.6, ease: 'power2.inOut' },
        1.85,
      );
      // The flat spine seats into the gap, in line with the other books.
    },
    [],
    b7,
  );
  const b8 = b7 + 2.7;

  // Beat 7 — the book is filed. Fade the cinematic straight into the
  // home page behind it — no hold, no fade to black.
  T.call(() => emit('blackout'), [], b8);
  T.to(ov, { opacity: 0, duration: 1.2, ease: 'power1.inOut' }, b8 + 0.1);
}

defineExpose({ start });
</script>

<template>
  <div
    ref="overlay"
    class="bind-overlay"
    role="dialog"
    aria-label="Binding the manuscript"
  >
    <!-- The clone shelf: 1-for-1 match for slotting. Hidden behind the desk
         until the shelf beat. -->
    <div ref="shelfClone" class="bind-shelf-clone" aria-hidden="true">
      <Bookshelf :backdrop="true" :interactive="false" :show-manuscript="false" />
    </div>

    <!-- The desk: binding happens here, same desk all the time. -->
    <div ref="backdrop" class="bind-desk" aria-hidden="true">
      <DeskClutter />
      <DeskPencil />
      <DeskCandle v-if="bonusContent" :lit="true" :smoking="false" />
      <DeskPhone v-if="bonusContent" />
      <FirstDraft v-if="bonusContent" />
      <RemoteControl v-if="bonusContent" :ledOn="false" color="#ff0000" />
    </div>

    <!-- The neat stack forms here. -->
    <div ref="stack" class="bind-stack" aria-hidden="true"></div>

    <!-- The stamped MANUSCRIPT cover: drops in front of the stack,
         stamp facing the viewer, then flies away on its own. The
         stamp is the manuscript's own logo lockup, like its front
         page — not the MANUSCRIPT text. -->
    <div ref="msCover" class="bind-mscover" aria-hidden="true">
      <div class="bind-mscover-frame">
        <p v-if="isDefaultName" class="bind-mscover-stamp bind-mscover-stamp-logo" aria-hidden="true">
          <img class="bind-mscover-monogram" src="/img/gws-monogram-ink.png" alt="" />
          <img class="bind-mscover-wordmark" src="/img/gws-wordmark-ink.png" alt="" />
        </p>
        <p v-else class="bind-mscover-stamp">Manuscript</p>
        <p class="bind-mscover-sub">Six pages &middot; first draft</p>
      </div>
    </div>

    <!-- The bound book cover: the wordmark when it's the GWS book
         under its default name (seal stamped at the top), otherwise
         the typed cover. Nothing is typed in the binding — the cover
         is dressed from the start and only the seal is stamped. -->
    <div ref="coverEl" class="bind-cover" aria-hidden="true">
      <div class="bind-cover-frame">
        <template v-if="isDefaultName">
          <WaxStamp :play="stampPlay" :size="64" class="bind-cover-stamp" />
          <img class="bind-cover-wordmark" src="/img/gws-wordmark-cream.png" alt="Gray Web Solutions" />
        </template>
        <template v-else>
          <WaxStamp :play="stampPlay" :size="64" class="bind-cover-stamp" />
          <span class="bind-mark">{{ settings.logoMark }}</span>
          <p class="bind-title">{{ settings.siteName }}<em>.</em></p>
          <p class="bind-tag"><em>Websites that tell stories.</em></p>
          <p class="bind-by">Chris Gray</p>
        </template>
      </div>
    </div>

    <!-- The finished book as a 3D object: lifts and files itself.
         Same cover as the flat one — wordmark with the seal at the
         top, so the stamp and the finished book agree. -->
    <div ref="book3d" class="bind-book3d" aria-hidden="true">
      <div class="b3d-face b3d-front">
        <div class="b3d-frame">
          <!-- The seal, stamped on the flat cover a beat earlier — it
               rides along when the book goes 3D. -->
          <img class="b3d-seal" src="/img/gws-seal.png" alt="" aria-hidden="true" />
          <template v-if="isDefaultName">
            <img class="b3d-wordmark" src="/img/gws-wordmark-cream.png" alt="Gray Web Solutions" />
          </template>
          <template v-else>
            <span class="b3d-mark">{{ settings.logoMark }}</span>
            <p class="b3d-title">{{ settings.siteName }}<em>.</em></p>
            <p class="b3d-tag"><em>Websites that tell stories.</em></p>
            <p class="b3d-by">Chris Gray</p>
          </template>
        </div>
      </div>
      <div class="b3d-face b3d-spine"><span>{{ settings.siteName }}</span></div>
      <div class="b3d-face b3d-pages"></div>
    </div>

    <!-- Flat spine: after the 3D turn, the book goes 2D again and
         scales to fit the shelf gap. -->
    <div ref="flatSpine" class="bind-flat-spine" aria-hidden="true">
      <span>{{ settings.siteName }}</span>
    </div>

    <!-- Fade-to-black veil for the final beat. -->
    <div ref="veil" class="bind-veil" aria-hidden="true"></div>

    <button
      v-if="playing"
      type="button"
      class="bind-skip"
      @click="skip"
    >
      Skip
    </button>
  </div>
</template>

<style scoped>
.bind-overlay {
  position: fixed;
  inset: 0;
  z-index: 2000;
  display: none;
  overflow: hidden;
}
.bind-desk {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(
      120% 90% at 50% 10%,
      #5a3a24 0%,
      #3d2617 55%,
      #241610 100%
    );
  overflow: hidden;
  /* Match the manuscript desk's layout variables so props position correctly. */
  --desk-h: 100svh;
  --desk-pl: 120px;
  --desk-pr: 60px;
}
@media (max-width: 640px) {
  .bind-desk {
    --desk-pl: 70px;
    --desk-pr: 44px;
  }
}
/* Clone shelf: sits behind the desk, revealed when the desk fades.
   1-for-1 match with the Office shelf for a seamless handoff. */
.bind-shelf-clone {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #1a1210;
}
.bind-skip {
  position: absolute;
  top: max(1rem, env(safe-area-inset-top));
  right: 1.1rem;
  z-index: 2;
  background: none;
  border: 1px solid rgba(235, 225, 210, 0.35);
  border-radius: 999px;
  color: rgba(235, 225, 210, 0.75);
  font-size: 0.8rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 0.55em 1.1em;
  cursor: pointer;
}
.bind-skip:active {
  background: rgba(235, 225, 210, 0.12);
}
.bind-stack {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 220px;
  height: 300px;
  transform: translate(-50%, -50%);
  pointer-events: none;
}
/* These cards are built with document.createElement, so they never get
   the scoped attribute — :deep() lets the styles reach them. */
.bind-stack :deep(.bind-page),
.bind-stack :deep(.pile-page) {
  position: absolute;
  inset: 0;
  background: var(--page);
  border: 1px solid var(--line-soft);
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.35);
}
/* In dark mode the pages stay light paper so the stamped numbers read. */
html[data-theme='dark'] .bind-stack :deep(.bind-page),
html[data-theme='dark'] .bind-stack :deep(.pile-page) {
  background: #e8dcc2;
  border-color: rgba(60, 45, 10, 0.35);
}
/* Numbered stand-ins for pages not in the pile. */
:deep(.bind-page) {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  padding: 1rem;
  text-align: center;
}
:deep(.bind-num) {
  font-family: var(--serif);
  font-size: 1.8rem;
  font-weight: 600;
  color: rgba(74, 52, 32, 0.6);
  user-select: none;
}
:deep(.bind-label) {
  font-family: var(--serif);
  font-size: 0.85rem;
  color: rgba(74, 52, 32, 0.75);
  user-select: none;
  line-height: 1.3;
}
/* The stamped MANUSCRIPT cover: paper, big stamp, sits in front of
   the stack facing the viewer, then flies away on its own. */
.bind-mscover {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 220px;
  height: 300px;
  display: none;
  align-items: center;
  justify-content: center;
  background: var(--page);
  border: 1px solid var(--line);
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.5);
  z-index: 2;
}
.bind-mscover-frame {
  flex: 1;
  margin: 13px;
  border: 2px dashed rgba(120, 90, 60, 0.45);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 1.2rem 0.8rem;
  gap: 0.6rem;
}
.bind-mscover-stamp {
  font-family: var(--serif);
  font-size: clamp(1.1rem, 5.5vw, 1.5rem);
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: rgba(120, 70, 40, 0.82);
  margin: 0;
  transform: rotate(-4deg);
  border: 3px double rgba(120, 70, 40, 0.6);
  padding: 0.35em 0.5em 0.35em 0.65em;
  max-width: 100%;
  box-sizing: border-box;
}
/* The manuscript's own logo lockup as its stamp — monogram in the
   copper box beside the wordmark, in the same double border. */
.bind-mscover-stamp-logo {
  display: inline-flex;
  align-items: center;
  gap: 0.5em;
  padding: 0.45em 0.6em;
}
.bind-mscover-monogram {
  height: 1.7rem;
  width: auto;
  background: var(--ember);
  border-radius: 4px;
  padding: 0.15em 0.35em;
  display: block;
}
.bind-mscover-wordmark {
  height: 1.05rem;
  width: auto;
  display: block;
}
.bind-mscover-sub {
  font-size: 0.85rem;
  color: rgba(60, 45, 30, 0.65);
  margin: 0;
}
.bind-cover {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 260px;
  height: 340px;
  transform: translate(-50%, -50%);
  display: none;
  align-items: center;
  justify-content: center;
  background: linear-gradient(145deg, #1a120b 0%, #0f0a06 100%);
  border: 1px solid rgba(208, 138, 78, 0.35);
  box-shadow:
    0 24px 60px rgba(0, 0, 0, 0.6),
    inset 0 0 40px rgba(0, 0, 0, 0.5);
}
/* The finished cover, matching the bound book on the home page:
   wordmark with the seal stamped at the top (typed cover for a
   renamed site). */
.bind-cover-frame {
  flex: 1;
  margin: 13px;
  border: 1px solid rgba(208, 138, 78, 0.4);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 1.2rem 0.8rem;
  gap: 0.55rem;
}
.bind-cover-wordmark {
  width: min(78%, 210px);
  height: auto;
  display: block;
  flex: none;
}
.bind-mark {
  font-family: var(--serif);
  font-style: italic;
  color: #d08a4e;
  font-size: 1.5rem;
}
.bind-title {
  font-family: var(--serif);
  font-weight: 480;
  font-size: clamp(1.9rem, 8vw, 2.5rem);
  line-height: 1.02;
  letter-spacing: -0.01em;
  margin: 0;
  color: #f2ecdf;
}
.bind-title em {
  font-style: italic;
  color: #d08a4e;
  font-weight: 400;
}
.bind-tag {
  font-family: var(--serif);
  font-style: italic;
  color: #a7a192;
  font-size: 0.98rem;
  margin: 0.35rem 0 0;
}
.bind-by {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #6f6a5e;
  margin: auto 0 0;
}
/* The wax stamp on the bound cover: at the top of the frame, above
   the wordmark — the same spot the seal sits on the finished book. */
.bind-cover-stamp {
  margin-bottom: 0.9rem;
  flex: none;
}
/* The finished book as a 3D object: front, spine, page block. */
.bind-book3d {
  --t: 36px;
  position: absolute;
  left: 50%;
  top: 50%;
  width: 260px;
  height: 340px;
  transform-style: preserve-3d;
  display: none;
  opacity: 0;
  z-index: 3;
  /* No filter here — filter flattens preserve-3d into a flat card. */
}
.b3d-face {
  position: absolute;
}
.b3d-front {
  inset: 0;
  transform: translateZ(calc(var(--t) / 2));
  background: linear-gradient(145deg, #1a120b 0%, #0f0a06 100%);
  border: 1px solid rgba(208, 138, 78, 0.35);
  box-shadow: inset 0 0 40px rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}
.b3d-frame {
  flex: 1;
  margin: 13px;
  border: 1px solid rgba(208, 138, 78, 0.4);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 1.2rem 0.8rem;
  gap: 0.55rem;
}
.b3d-mark {
  font-family: var(--serif);
  font-style: italic;
  color: #d08a4e;
  font-size: 1.5rem;
}
.b3d-title {
  font-family: var(--serif);
  font-weight: 480;
  font-size: clamp(1.9rem, 8vw, 2.5rem);
  line-height: 1.02;
  letter-spacing: -0.01em;
  margin: 0;
  color: #f2ecdf;
}
.b3d-title em {
  font-style: italic;
  color: #d08a4e;
  font-weight: 400;
}
.b3d-tag {
  font-family: var(--serif);
  font-style: italic;
  color: #a7a192;
  font-size: 0.98rem;
  margin: 0.35rem 0 0;
}
.b3d-by {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #6f6a5e;
  margin: auto 0 0;
}
/* The seal on the 3D book's front, at the top above the wordmark —
   the same spot the stamp lands on the flat cover. */
.b3d-seal {
  display: block;
  width: 64px;
  height: 64px;
  margin-bottom: 0.9rem;
  flex: none;
  transform: rotate(-7deg);
  filter: drop-shadow(0 3px 5px rgba(0, 0, 0, 0.5));
}
.b3d-wordmark {
  width: min(78%, 210px);
  height: auto;
  display: block;
  flex: none;
}
.b3d-spine {
  top: 0;
  bottom: 0;
  left: 0;
  width: var(--t);
  transform: rotateY(-90deg) translateZ(calc(var(--t) / 2));
  background: linear-gradient(to bottom, #1d140c 0%, #100c07 100%);
  border-left: 1px solid rgba(208, 138, 78, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}
.b3d-spine span {
  writing-mode: vertical-rl;
  font-size: 0.62rem;
  font-weight: 600;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  /* Same cream as the cover wordmark, so cover and spine agree. */
  color: #faf6ec;
  white-space: nowrap;
}
.b3d-pages {
  top: 1.5%;
  bottom: 1.5%;
  right: 0;
  width: var(--t);
  transform: rotateY(90deg) translateZ(calc(var(--t) / 2));
  background: repeating-linear-gradient(
    to bottom,
    #d3c096 0 2px,
    #a68f63 2px 3px
  );
}
/* Flat spine: the 2D book that seats into the shelf gap. */
.bind-flat-spine {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 52px;
  height: 230px;
  display: none;
  opacity: 0;
  z-index: 3;
  background: linear-gradient(to bottom, #1d140c 0%, #100c07 100%);
  border-left: 1px solid rgba(208, 138, 78, 0.4);
  border-radius: 3px 3px 0 0;
  align-items: center;
  justify-content: center;
}
.bind-flat-spine span {
  writing-mode: vertical-rl;
  font-family: var(--serif);
  color: #d08a4e;
  font-size: 1rem;
  letter-spacing: 0.08em;
  white-space: nowrap;
}
/* Fade-to-black veil for the final beat. */
.bind-veil {
  position: absolute;
  inset: 0;
  background: #000;
  opacity: 0;
  pointer-events: none;
  z-index: 5;
}
.bind-skip {
  z-index: 6;
}
</style>
