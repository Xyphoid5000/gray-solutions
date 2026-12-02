<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
import { manuscriptBound } from '../lib/manuscript';
import Book from './Book.vue';
import BookSandwich from './BookSandwich.vue';
import { useSettingsStore } from '../stores/settings';
import { useDeviceStore } from '../stores/device';
import { useOfficeStore } from '../stores/office';
import { storeToRefs } from 'pinia';

withDefaults(
  defineProps<{
    /** The manuscript / spine can be clicked to open the book. */
    interactive?: boolean;
    /** Show the manuscript object in front of the books. */
    showManuscript?: boolean;
    /** Pure scenery: dim, out-of-focus bookcase behind the home hero.
        No titles, no foreground, no interaction. */
    backdrop?: boolean;
  }>(),
  { interactive: false, showManuscript: true, backdrop: false },
);

const emit = defineEmits(['open-book']);

/** The finished book lives in the slot once the reader binds it.
    Session-scoped — every visit starts with the slot empty. */
const isBound = manuscriptBound;

const { siteName, logoMark } = storeToRefs(useSettingsStore());

interface ShelfBook {
  title: string;
  author?: string;
  color: string;
  h: number;
  w: number;
  synopsis: string;
}

/** The shelf: the same set of books, used identically everywhere. */
const SHELF_BOOKS: ShelfBook[] = [
  { title: 'Pride and Prejudice', color: '#1f3a5a', h: 212, w: 40, synopsis: 'Two people who are perfect for each other spend 400 pages pretending they are not.' },
  { title: 'Frankenstein', color: '#2e4a2e', h: 244, w: 48, synopsis: 'A college dropout builds a man, then complains about it for the rest of his life.' },
  { title: 'Jane Eyre', color: '#5a3a1f', h: 222, w: 42, synopsis: 'An orphan gets a job, falls for her boss, discovers he hid his wife in the attic. As you do.' },
  { title: 'Dracula', color: '#3a1f3a', h: 236, w: 44, synopsis: 'A group chat of Victorians try to cancel a vampire. Told entirely through emails.' },
  { title: 'Wuthering Heights', color: '#1f4a4a', h: 206, w: 38, synopsis: 'Two terrible people are terrible to each other on a windy hill. Everyone suffers.' },
];
/** Split around the binding slot: 3 left, 2 right. */
const shelfLeft = SHELF_BOOKS.slice(0, 3);
const shelfRight = SHELF_BOOKS.slice(3);
/** Five more classics for larger screens, flanking the row — same
    books, same behavior, just more shelf to fill on desktop. */
const NEW_BOOKS: ShelfBook[] = [
  { title: 'Moby-Dick', author: 'Herman Melville', color: '#26435c', h: 228, w: 30, synopsis: 'A captain\u2019s obsessive hunt for a white whale, padded with 200 pages of whaling facts.' },
  { title: 'The Great Gatsby', author: 'F. Scott Fitzgerald', color: '#3d2b52', h: 208, w: 30, synopsis: 'A mysterious millionaire throws lavish parties to win back a lost love. The Jazz Age, dissected.' },
  { title: '1984', author: 'George Orwell', color: '#4a2323', h: 240, w: 32, synopsis: 'A man rewrites history for the Party, then dares to think for himself. Big Brother is watching.' },
  { title: 'The Picture of Dorian Gray', author: 'Oscar Wilde', color: '#4f3a24', h: 216, w: 32, synopsis: 'A beautiful young man stays young while his portrait does all the aging \u2014 and all the sinning.' },
  { title: 'Of Mice and Men', author: 'John Steinbeck', color: '#413c28', h: 204, w: 30, synopsis: 'Two drifters chase the American Dream through the Depression. It ends the way Steinbeck ends things.' },
];
const newLeft = NEW_BOOKS.slice(0, 3);
const newRight = NEW_BOOKS.slice(3);
/** The extra books only exist where there's room — large screens. */
const showExtraBooks = computed(() => useDeviceStore().isDesktop);

/** Sandwich mode: every book becomes a topping. The Gray Web Solutions
    book is the patty — the main event. */
interface SandwichLayer {
  book: ShelfBook | 'ours';
  title: string;
  topping: string;
  color: string;
}
const TOPPINGS: Record<string, { topping: string; color: string }> = {
  'Pride and Prejudice': { topping: 'Lettuce', color: '#6fa85c' },
  'Frankenstein': { topping: 'Swiss cheese', color: '#e8c96a' },
  'Jane Eyre': { topping: 'Tomato', color: '#d9534f' },
  'Dracula': { topping: 'Pickled beet', color: '#8e244d' },
  'Wuthering Heights': { topping: 'Bacon', color: '#a85b3f' },
};
const sandwichLayers = computed<SandwichLayer[]>(() => {
  const layers = SHELF_BOOKS.map((b) => ({
    book: b as ShelfBook | 'ours',
    title: b.title,
    topping: TOPPINGS[b.title].topping,
    color: TOPPINGS[b.title].color,
  }));
  if (isBound.value) {
    layers.push({ book: 'ours', title: siteName.value, topping: 'The patty', color: '#6b4226' });
  }
  return layers;
});
const sandwich = computed(() => useSettingsStore().sandwich);
function toggleLayer(layer: SandwichLayer) {
  if (layer.book === 'ours') toggleOurs();
  else toggleBook(layer.book);
}

/** The currently selected (floating) book. Null when none. */
const selectedBook = ref<ShelfBook | 'ours' | null>(null);

/** The book under the pointer. Its shelf copy hides while hovered, so
    the shelf never shows a double of a book that is out or lifting. */
const hoveredBook = ref<ShelfBook | 'ours' | null>(null);

/** Pulled / hovered matching compares the stable title, NOT the object:
    a ref stores a reactive proxy of the book while the shelf lists hold
    the raw objects, so `selectedBook === book` is always false. Titles
    are unique across the shelf. 'ours' is matched as a string. */
const selectedTitle = computed(() => {
  const b = selectedBook.value;
  return b && b !== 'ours' ? b.title : null;
});
const hoveredTitle = computed(() => {
  const b = hoveredBook.value;
  return b && b !== 'ours' ? b.title : null;
});

/** Toggle a book: show its 3D version in an overlay, or dismiss. */
function toggleBook(book: ShelfBook) {
  // Title match, for the same proxy-vs-raw reason as selectedTitle:
  // the stored value is a reactive proxy, never `===` the raw book.
  if (selectedTitle.value === book.title) selectedBook.value = null;
  else selectedBook.value = book;
}

/** Gray Web Solutions: tap shows its 3D version, tap again dismisses.
    The "Open the book" button (not the book itself) opens it. */
function toggleOurs() {
  if (selectedBook.value === 'ours') selectedBook.value = null;
  else selectedBook.value = 'ours';
}

/** Desktop spin: dragging a book with a mouse is fiddly, so the
    selected book also rotates with the arrow keys — the same Y axis
    the drag spins (Book.rotateBy). The sandwich has no Book to spin,
    so only real books get the helper. */
const bookRef = ref<InstanceType<typeof Book> | null>(null);
const showRotateHint = ref(false);
watch(selectedBook, (b) => {
  // Arrow keys are a desktop affordance — touch devices don't get the hint.
  const isTouch = typeof window !== 'undefined' && window.matchMedia('(hover: none)').matches;
  showRotateHint.value = !!b && !(b === 'ours' && sandwich.value) && !isTouch;
  // Putting a book back clears any stale hover, so its shelf copy
  // never stays hidden after the overlay closes.
  if (!b) hoveredBook.value = null;
});
/** Leaving book view clears any pulled book — the shelf always lands clean. */
watch(() => useOfficeStore().view, (v) => {
  if (v === 'shelf') selectedBook.value = null;
});
function onShelfKey(e: KeyboardEvent) {
  if (e.key !== 'ArrowLeft' && e.key !== 'ArrowRight') return;
  // The open book owns the arrow keys — page turns, not shelf spins.
  if (useOfficeStore().view === 'desk') return;
  if (!selectedBook.value || !bookRef.value) return;
  e.preventDefault();
  bookRef.value.rotateBy(e.key === 'ArrowLeft' ? -15 : 15);
  showRotateHint.value = false;
}
onMounted(() => window.addEventListener('keydown', onShelfKey));
onUnmounted(() => window.removeEventListener('keydown', onShelfKey));
</script>

<template>
  <section
    class="bookshelf-hero"
    :class="{ 'is-bound': isBound, 'is-backdrop': backdrop }"
    :aria-hidden="backdrop || undefined"
    aria-label="Bookshelf"
  >
    <div class="bs-case" aria-hidden="true">
      <div class="bs-cornice"></div>
      <div class="bs-shelf">
        <div v-if="!sandwich" class="bs-books">
          <!-- Extra classics on larger screens: same books, same behavior. -->
          <template v-if="showExtraBooks">
            <div
              v-for="b in newLeft"
              :key="b.title"
              role="button"
              tabindex="0"
              class="bs-book"
              :class="{ 'is-interactive': interactive, 'is-pulled': selectedTitle === b.title, 'is-hovered': hoveredTitle === b.title }"
              :style="{ height: b.h + 'px', width: b.w + 'px', background: b.color }"
              :aria-label="b.title"
              @click="interactive && toggleBook(b)"
              @keydown.enter="interactive && toggleBook(b)"
              @keydown.space.prevent="interactive && toggleBook(b)"
              @mouseenter="interactive && (hoveredBook = b)"
              @mouseleave="hoveredBook = null"
            >
              <span class="bs-spine-label">{{ b.title }}</span>
            </div>
          </template>
          <div
            v-for="b in shelfLeft"
            :key="b.title"
            role="button"
            tabindex="0"
            class="bs-book"
            :class="{ 'is-interactive': interactive, 'is-pulled': selectedTitle === b.title, 'is-hovered': hoveredTitle === b.title }"
            :style="{ height: b.h + 'px', width: b.w + 'px', background: b.color }"
            :aria-label="b.title"
            @click="interactive && toggleBook(b)"
            @keydown.enter="interactive && toggleBook(b)"
            @keydown.space.prevent="interactive && toggleBook(b)"
            @mouseenter="interactive && (hoveredBook = b)"
            @mouseleave="hoveredBook = null"
          >
            <span class="bs-spine-label">{{ b.title }}</span>
          </div>
          <template v-if="isBound">
            <div
              role="button"
              tabindex="0"
              class="bs-book bs-ours"
              :class="{ 'is-interactive': interactive, 'is-pulled': selectedBook === 'ours', 'is-hovered': hoveredBook === 'ours' }"
              :style="{ height: '230px', width: '52px' }"
              :aria-label="`${siteName} — open the book`"
              data-bind-slot
              @click="interactive && toggleOurs()"
              @keydown.enter="interactive && toggleOurs()"
              @keydown.space.prevent="interactive && toggleOurs()"
              @mouseenter="interactive && (hoveredBook = 'ours')"
              @mouseleave="hoveredBook = null"
            >
              <span class="bs-spine-label">{{ siteName }}</span>
            </div>
          </template>
          <template v-else>
            <div class="bs-slot-empty" data-bind-slot aria-hidden="true"></div>
          </template>
          <div
            v-for="b in shelfRight"
            :key="b.title"
            role="button"
            tabindex="0"
            class="bs-book"
            :class="{ 'is-interactive': interactive, 'is-pulled': selectedTitle === b.title, 'is-hovered': hoveredTitle === b.title }"
            :style="{ height: b.h + 'px', width: b.w + 'px', background: b.color }"
            :aria-label="b.title"
            @click="interactive && toggleBook(b)"
            @keydown.enter="interactive && toggleBook(b)"
            @keydown.space.prevent="interactive && toggleBook(b)"
            @mouseenter="interactive && (hoveredBook = b)"
            @mouseleave="hoveredBook = null"
          >
            <span class="bs-spine-label">{{ b.title }}</span>
          </div>
          <template v-if="showExtraBooks">
            <div
              v-for="b in newRight"
              :key="b.title"
              role="button"
              tabindex="0"
              class="bs-book"
              :class="{ 'is-interactive': interactive, 'is-pulled': selectedTitle === b.title, 'is-hovered': hoveredTitle === b.title }"
              :style="{ height: b.h + 'px', width: b.w + 'px', background: b.color }"
              :aria-label="b.title"
              @click="interactive && toggleBook(b)"
              @keydown.enter="interactive && toggleBook(b)"
              @keydown.space.prevent="interactive && toggleBook(b)"
              @mouseenter="interactive && (hoveredBook = b)"
              @mouseleave="hoveredBook = null"
            >
              <span class="bs-spine-label">{{ b.title }}</span>
            </div>
          </template>
        </div>
        <div v-else class="bs-sandwich" aria-label="Sandwich mode: every book is a topping">
          <div class="sw-bun sw-bun-top" aria-hidden="true"></div>
          <button
            v-for="layer in [...sandwichLayers].reverse()"
            :key="layer.title"
            type="button"
            class="sw-layer"
            :class="{ 'is-interactive': interactive, 'is-pulled': layer.book === 'ours' ? selectedBook === 'ours' : selectedTitle === layer.title, 'is-hovered': layer.book === 'ours' ? hoveredBook === 'ours' : hoveredTitle === layer.title }"
            :style="{ background: layer.color }"
            :aria-label="`${layer.title} — ${layer.topping}`"
            @click="interactive && toggleLayer(layer)"
            @mouseenter="interactive && (hoveredBook = layer.book)"
            @mouseleave="hoveredBook = null"
          >
            <span class="sw-topping">{{ layer.topping }}</span>
            <span class="sw-title">{{ layer.title }}</span>
          </button>
          <div class="sw-bun sw-bun-bottom" aria-hidden="true"></div>
        </div>
        <div class="bs-plank"></div>
      </div>
    </div>
    <div v-if="backdrop" class="bs-blur-veil" aria-hidden="true"></div>

    <div v-if="!backdrop" class="bs-foreground">
      <button
        v-if="showManuscript && !isBound"
        type="button"
        class="bs-manuscript"
        :class="{ 'is-interactive': interactive }"
        @click="interactive && emit('open-book')"
        aria-label="Read the manuscript"
      >
        <span class="bs-ms-stack" aria-hidden="true">
          <i></i><i></i><i></i>
          <span class="bs-ms-stamp"><span>Manuscript</span></span>
        </span>
        <span class="bs-ms-label"
          >Read the manuscript <span aria-hidden="true">&rarr;</span></span
        >
      </button>
      <p v-if="showManuscript && !isBound" class="bs-hint">
        Six pages &middot; best read front to back
      </p>
    </div>

    <!-- 3D book overlay: tap a spine to see its 3D Book.vue version drop in.
         Uses the same real Book component as the binding cinematic. -->
    <div
      v-if="selectedBook"
      class="bs-book-overlay"
      @click="selectedBook = null"
    >
      <div class="bs-book-drop" @click.stop>
        <Book
          v-if="selectedBook === 'ours' && !sandwich"
          ref="bookRef"
          :title="siteName"
          color="#1a1a1a"
          :width="36"
          :height="220"
          :pulled="true"
          :interactive="true"
          :mark="logoMark"
          tagline="Websites that tell stories."
          author="Chris Gray"
          :showBonusToggle="true"
        />
        <!-- Sandwich mode: the book is a sandwich — buns, chapter
             toppings, no pages. -->
        <div v-else-if="selectedBook === 'ours'" class="bs-sw-wrap">
          <BookSandwich />
        </div>
        <Book
          v-else
          ref="bookRef"
          :title="selectedBook.title"
          :color="selectedBook.color"
          :synopsis="selectedBook.synopsis"
          :author="selectedBook.author"
          :width="32"
          :height="200"
          :pulled="true"
          :interactive="true"
        />
        <div class="bs-book-buttons">
          <button
            v-if="selectedBook === 'ours'"
            type="button"
            class="bs-overlay-open"
            @click="emit('open-book')"
          >
            Open the book <span aria-hidden="true">&rarr;</span>
          </button>
          <button
            type="button"
            class="bs-overlay-close"
            @click="selectedBook = null"
            aria-label="Put the book back"
          >
            &times;
          </button>
        </div>
        <!-- Desktop spin helper: dragging with a mouse is fiddly. -->
        <div
          v-if="showRotateHint"
          class="bs-rotate-hint"
          role="status"
        >
          <span>Use your arrow keys to rotate</span>
          <button
            type="button"
            class="bs-rotate-hint-close"
            @click="showRotateHint = false"
            aria-label="Dismiss"
          >
            &times;
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.bookshelf-hero {
  position: relative;
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  /* Let the pulled book overflow visibly — the page (overflow-x: hidden
     on body) still prevents horizontal scroll. */
  overflow: visible;
  background:
    radial-gradient(
      130% 100% at 50% 0%,
      #2a1d12 0%,
      #170f08 52%,
      #0b0705 100%
    );
}
/* (bs-vignette removed — the wall behind the shelf stays clean.) */

/* Backdrop mode: the shelf is pure scenery behind the home hero.
   No dimming — a clear veil over it carries the blur. */
.bookshelf-hero.is-backdrop {
  position: absolute;
  inset: 0;
  min-height: 0;
  pointer-events: none;
}
.bookshelf-hero.is-backdrop .bs-case {
  /* Scale is on the base .bs-case — all modes match. */
}
.bs-blur-veil {
  position: absolute;
  inset: 0;
  background: transparent;
  backdrop-filter: blur(7px);
  -webkit-backdrop-filter: blur(7px);
  pointer-events: none;
}
.bs-kicker {
  position: absolute;
  top: max(5.75rem, calc(env(safe-area-inset-top) + 5.25rem));
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.32em;
  text-transform: uppercase;
  color: rgba(232, 205, 150, 0.6);
  margin: 0;
}
/* The bookcase. Sized directly — no transform scale, which would flatten
   the 3D book pull-out and overflow small screens. Scaled ~10% down
   with zoom instead: zoom scales layout (the mobile rule below already
   relies on it), the pulled-book overlay lives outside .bs-case so the
   3D pull-out is untouched, and the spines stay legible. */
.bs-case {
  position: relative;
  width: min(540px, 94vw);
  zoom: 0.9;
  border-left: 14px solid transparent;
  border-right: 14px solid transparent;
  border-image: linear-gradient(to bottom, #4a2e18, #2b1a0e) 1;
  padding: 0 10px;
  /* Sit in the mural's perspective: the wall photo is shot slightly off
     straight-on, so the case gets the same subtle turn. */
  transform: perspective(1400px) rotateY(-1.5deg);
}
/* Desktop: a few more books join the row — snugger padding so the
   original case still fits them all. */
@media (min-width: 641px) {
  .bs-case {
    padding: 0 6px;
  }
  .bs-books {
    padding: 0 4px;
  }
}
.bs-cornice {
  height: 18px;
  margin: 0 -24px;
  background: linear-gradient(180deg, #54341b 0%, #33200f 70%, #211307 100%);
  border-radius: 4px 4px 0 0;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.5);
}
.bs-shelf {
  margin-top: 26px;
}
.bs-books {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  gap: 7px;
  min-height: 244px;
  padding: 0 6px;
  position: relative;
  perspective: 900px;
}
/* Interactive books: clickable, 3D. */
.bs-book.is-interactive {
  cursor: pointer;
  transform-style: preserve-3d;
  transition: transform 0.6s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s ease;
}
.bs-book.is-interactive:hover {
  filter: brightness(1.12);
}
/* Sandwich mode: the shelf becomes a sandwich, every book a topping. */
.bs-sandwich {
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: flex-end;
  gap: 3px;
  width: min(320px, 80vw);
  margin: 0 auto;
  min-height: 244px;
  padding: 0 6px;
}
.sw-bun {
  height: 34px;
  background: linear-gradient(180deg, #e0aa5e 0%, #c98f45 60%, #a87434 100%);
}
.sw-bun-top {
  border-radius: 120px 120px 14px 14px;
  position: relative;
}
.sw-bun-top::after {
  content: '';
  position: absolute;
  inset: 6px 18px;
  background-image: radial-gradient(ellipse 5px 3px at 50% 50%, #f7e3b8 60%, transparent 61%);
  background-size: 26px 12px;
  opacity: 0.8;
}
.sw-bun-bottom {
  border-radius: 10px 10px 26px 26px;
  height: 26px;
}
.sw-layer {
  border: 0;
  border-radius: 16px;
  min-height: 34px;
  padding: 5px 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  color: rgba(20, 12, 6, 0.92);
  font-size: 0.72rem;
  cursor: default;
  box-shadow: inset 0 -3px 6px rgba(0, 0, 0, 0.25), inset 0 2px 3px rgba(255, 255, 255, 0.25);
  transition: opacity 0.3s ease;
}
.sw-layer.is-interactive {
  cursor: pointer;
}
.sw-layer:active {
  filter: brightness(1.1);
}
.sw-topping {
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.68rem;
}
.sw-title {
  font-style: italic;
  opacity: 0.85;
  text-align: right;
}
/* Pulled out: lift, come forward, turn to show the front cover. */
.bs-book .bs-spine-label {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
}
/* Gray Web Solutions: clickable when bound + interactive. */
.bs-ours.is-interactive {
  cursor: pointer;
  opacity: 1;
}
/* Open button appears when Gray Web Solutions is floating. */
.bs-open {
  position: absolute;
  left: 50%;
  bottom: -3.2rem;
  transform: translateX(-50%);
  background: rgba(208, 138, 78, 0.16);
  border: 1px solid rgba(208, 138, 78, 0.55);
  border-radius: 999px;
  color: #e8cd96;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  padding: 0.65em 1.4em;
  cursor: pointer;
  white-space: nowrap;
  z-index: 11;
}
.bs-open:hover {
  background: rgba(208, 138, 78, 0.28);
}
.bs-book {
  position: relative;
  flex-shrink: 0;
  writing-mode: vertical-rl;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--serif);
  font-size: 0.68rem;
  letter-spacing: 0.12em;
  /* One cream for every spine — the same #faf6ec as the pulled book's
     spine label, the binding spine, and the cover wordmark. */
  color: #faf6ec;
  border-radius: 3px 3px 0 0;
  padding: 16px 0;
  white-space: nowrap;
  box-shadow:
    inset -4px 0 7px rgba(0, 0, 0, 0.4),
    inset 2px 0 3px rgba(255, 235, 200, 0.06);
  transition: opacity 0.3s ease;
}
/* A pulled-out or hovered book leaves its shelf slot empty — the shelf
   never shows a double of the book that is floating. The slot keeps
   its space (opacity, not display), so the row doesn't close up. */
.bs-book.is-pulled,
.bs-book.is-hovered,
.sw-layer.is-pulled,
.sw-layer.is-hovered {
  opacity: 0;
}
/* The GWS slot's label is ember, not cream, and its bound-state rule
   outranks the plain hide above — restate it here. */
.bookshelf-hero.is-bound .bs-ours.is-pulled,
.bookshelf-hero.is-bound .bs-ours.is-hovered {
  opacity: 0;
}
.bs-book .bs-spine-label {
  overflow: hidden;
  text-overflow: ellipsis;
}
/* The open slot — a visible gap waiting for the finished book. */
.bs-slot {
  flex-shrink: 0;
  width: 54px;
  align-self: flex-end;
  border-radius: 3px 3px 0 0;
  background: rgba(0, 0, 0, 0.35);
  box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.7);
  outline: 1px dashed rgba(232, 205, 150, 0.22);
  outline-offset: -5px;
  position: relative;
  display: flex;
  align-items: flex-end;
  justify-content: center;
}
/* When the bound book fills the slot, hide the placeholder outline. */
.bs-slot.is-filled {
  outline: none;
  background: transparent;
  box-shadow: none;
}
/* Empty slot placeholder — matches the bound book dimensions so the
   binding has a target to fly to. */
.bs-slot-empty {
  flex-shrink: 0;
  width: 52px;
  height: 230px;
  align-self: flex-end;
}
.bs-ours {
  writing-mode: vertical-rl;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(to bottom, #1d140c 0%, #100c07 100%);
  border-radius: 3px 3px 0 0;
  border-left: 1px solid rgba(208, 138, 78, 0.4);
  box-shadow: none;
  padding: 0;
  opacity: 0;
}
.bookshelf-hero.is-bound .bs-ours {
  opacity: 1;
}
.bs-ours span {
  font-family: var(--serif);
  font-size: 1rem;
  letter-spacing: 0.08em;
  color: #d08a4e;
  white-space: nowrap;
}
.bs-plank {
  height: 16px;
  margin: 0 -24px;
  background: linear-gradient(180deg, #4a2c17 0%, #2e1a0d 60%, #1d1008 100%);
  border-radius: 2px;
  box-shadow: 0 10px 26px rgba(0, 0, 0, 0.55);
}
/* The manuscript waits in front of the books. */
.bs-foreground {
  position: absolute;
  left: 0;
  right: 0;
  bottom: max(2.2rem, env(safe-area-inset-bottom));
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.6rem;
  z-index: 2;
  /* Let taps pass through to the shelf books behind, except on the
     actual hero/buttons. */
  pointer-events: none;
}
.bs-foreground .bs-manuscript,
.bs-foreground .bs-reopen,
.bs-foreground .bs-hint {
  pointer-events: auto;
}
.bs-manuscript {
  background: none;
  border: none;
  padding: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  cursor: pointer;
  transition: transform 0.35s ease;
}
.bs-manuscript.is-interactive:hover {
  transform: translateY(-6px);
}
.bs-manuscript.is-interactive:active {
  transform: translateY(-2px) scale(0.99);
}
.bs-ms-stack {
  position: relative;
  width: 186px;
  height: 118px;
  filter: drop-shadow(0 16px 26px rgba(0, 0, 0, 0.55));
}
.bs-ms-stack i {
  position: absolute;
  inset: 0;
  background: var(--page, #f2ecdf);
  border: 1px solid rgba(120, 90, 60, 0.4);
}
.bs-ms-stack i:nth-child(1) {
  transform: rotate(-5deg) translate(-7px, 5px);
}
.bs-ms-stack i:nth-child(2) {
  transform: rotate(4deg) translate(7px, 3px);
}
.bs-ms-stack i:nth-child(3) {
  transform: rotate(-1deg);
}
.bs-ms-stamp {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  font-family: var(--serif);
  font-size: 1.05rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: rgba(120, 70, 40, 0.85);
}
.bs-ms-stamp span {
  transform: rotate(-4deg);
  border: 3px double rgba(120, 70, 40, 0.6);
  padding: 0.35em 0.5em 0.35em 0.65em;
  background: rgba(242, 236, 223, 0.5);
}
.bs-ms-label {
  font-size: 0.95rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: #e8cd96;
}
.bs-hint {
  margin: 0;
  font-size: 0.78rem;
  letter-spacing: 0.08em;
  color: rgba(232, 205, 150, 0.85);
  text-shadow: 0 1px 8px rgba(0, 0, 0, 0.9), 0 0 2px rgba(0, 0, 0, 0.9);
}
/* Light mode: the day mural sits behind this text, so the gold needs to
   go deep and the dark glow has to go. */
html[data-theme='light'] .bs-hint,
html[data-theme='light'] .bs-ms-label,
html[data-theme='light'] .bs-reopen {
  color: #7a4d1c;
}
html[data-theme='light'] .bs-hint {
  text-shadow: none;
}
html[data-theme='light'] .bs-reopen {
  background: rgba(176, 106, 42, 0.1);
  border-color: rgba(176, 106, 42, 0.5);
}
.bs-reopen {
  background: rgba(208, 138, 78, 0.12);
  border: 1px solid rgba(208, 138, 78, 0.45);
  border-radius: 999px;
  color: #e8cd96;
  font-size: 0.95rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  padding: 0.7em 1.5em;
  cursor: pointer;
  transition: transform 0.3s ease, background 0.3s ease;
}
.bs-reopen:hover {
  transform: translateY(-3px);
  background: rgba(208, 138, 78, 0.2);
}
@media (max-width: 640px) {
  .bs-case {
    /* 0.78 × 0.9: the same ~10% scale-down as desktop, on top of the
       mobile fit. */
    zoom: 0.7;
  }
  .bs-ms-stack {
    width: 158px;
    height: 100px;
  }
  .bs-kicker {
    top: max(5.25rem, calc(env(safe-area-inset-top) + 4.75rem));
  }
}
html[data-theme='dark'] .bookshelf-hero {
  filter: brightness(0.82);
}
/* Gray Web Solutions front cover G. mark. */
.bs-front-mark {
  font-family: var(--serif);
  font-size: 2.2rem;
  font-weight: 700;
  color: rgba(232, 205, 150, 0.95);
  line-height: 1;
  margin-bottom: 0.5rem;
}
/* 3D book overlay: drops the real Book.vue in (no dimming). */
.bs-book-overlay {
  position: absolute;
  inset: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  animation: bs-overlay-in 0.25s ease;
}
@keyframes bs-overlay-in {
  from { opacity: 0; }
  to { opacity: 1; }
}
.bs-book-drop {
  position: relative;
  width: 100%;
  height: 100%;
  animation: bs-drop-in 0.45s cubic-bezier(0.2, 0.9, 0.3, 1.2);
  display: grid;
  grid-template-rows: 1fr auto 1fr;
  justify-items: center;
}
/* The pulled book lives in the middle row, so its visual center lands
   exactly at the overlay's vertical center. (The old -70px pose lift was
   removed in Book.vue: it only compensated the old bottom anchor, and the
   3D projection is vertically symmetric about the box.) */
.bs-book-drop .book3d.is-pulled {
  grid-row: 2;
  position: relative;
  left: auto;
  top: auto;
  bottom: auto;
  transform: none;
  margin: 0; /* shelf-row spacing must not throw off the centering */
}
/* Sandwich mode: the book-sandwich takes the pulled book's middle row. */
.bs-book-drop .bs-sw-wrap {
  grid-row: 2;
  align-self: center;
}
/* Buttons ride the bottom row, just under the book. The margin clears the
   3D book's visual overhang below its box, then leaves breathing room. */
.bs-book-buttons {
  grid-row: 3;
  align-self: start;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2.5rem;
  margin-top: 5rem;
}
/* Desktop spin helper: translucent pill — dragging with a mouse is
   fiddly, so the arrow keys rotate the selected book instead. */
.bs-rotate-hint {
  position: absolute;
  /* Halfway between the header and the pulled book. */
  top: 16%;
  left: 50%;
  transform: translateX(-50%);
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.55rem 0.6rem 0.55rem 1.1rem;
  border-radius: 999px;
  background: rgba(12, 8, 5, 0.72);
  border: 1px solid rgba(232, 205, 150, 0.35);
  color: rgba(232, 205, 150, 0.95);
  font-size: 0.82rem;
  letter-spacing: 0.04em;
  white-space: nowrap;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  animation: bs-overlay-in 0.3s ease;
}
.bs-rotate-hint-close {
  background: none;
  border: none;
  color: rgba(232, 205, 150, 0.7);
  font-size: 1.1rem;
  line-height: 1;
  cursor: pointer;
  padding: 0.2rem 0.4rem;
}
.bs-rotate-hint-close:hover {
  color: rgba(232, 205, 150, 1);
}
@keyframes bs-drop-in {
  from { transform: translateY(-60vh); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
.bs-overlay-open {
  font-family: var(--serif);
  font-size: 1rem;
  padding: 0.7rem 1.5rem;
  border-radius: 999px;
  border: 1px solid rgba(232, 205, 150, 0.4);
  background: rgba(232, 205, 150, 0.1);
  color: rgba(232, 205, 150, 0.95);
  cursor: pointer;
}
.bs-overlay-close {
  /* In-flow: centered below the book and its buttons. */
  position: static;
  font-size: 2rem;
  line-height: 1;
  background: none;
  border: none;
  color: rgba(232, 205, 150, 0.7);
  cursor: pointer;
  padding: 0.5rem;
}
</style>
