<script setup lang="ts">
/**
 * The desk phone, now tappable. Tap it to pick it up: it's PIN-locked
 * (the UV ink hides the code in four plain sentences). Three wrong
 * tries locks it for the session. Unlock it for Snake and Contacts —
 * calling Gray Web Solutions reveals the 10%-off code, and if the match
 * guy has quit, his contact appears so you can hire him back.
 */
import { computed, inject, ref, onMounted, onUnmounted, nextTick, type Ref } from 'vue';
import { activeDiscountCode } from '../lib/discount';
import { useModalA11y } from '../composables/useModalA11y';
import { useSettingsStore } from '../stores/settings';
import { useReferralStore } from '../stores/referral';
import { useBonusStore } from '../stores/bonus';
import { useDeviceStore } from '../stores/device';
import GamesMenu from './phone/GamesMenu.vue';
import { useHighScore } from './phone/useHighScore';
import { useNow } from '../composables/useNow';
import BrickBreaker from './phone/BrickBreaker.vue';
import FlappyBird from './phone/FlappyBird.vue';
import SpaceInvaders from './phone/SpaceInvaders.vue';
import Pong from './phone/Pong.vue';
import Frogger from './phone/Frogger.vue';
import MusicPlayer from './phone/MusicPlayer.vue';

/** `shortcut`: this is the desk phone — it answers the floating
    settings shortcut. Other instances (e.g. the binding cinematic's)
    ignore it. */
const props = defineProps<{ shortcut?: boolean; docked?: boolean }>();

const device = useDeviceStore();
/** Desktop (fine pointer / wide viewport): snake starts with the space
    bar and steers with the arrow keys. Mobile keeps tap + swipe. */
const isDesktop = computed(() => device.isDesktop);

const PIN = '4132';
const MAX_ATTEMPTS = 3;

/** The match guy's employment status, provided by the desk. */
interface MatchGuyPhoneApi {
  candleGone: Ref<boolean>;
  rehire: () => void;
}
const matchGuy = inject<MatchGuyPhoneApi | undefined>('matchGuy', undefined);
const guyQuit = computed(() => matchGuy?.candleGone.value ?? false);

/** The desk's light rig, provided by App — the LED controls below keep
    the wash, accent state and light sources in sync through it. */
const lights = inject<{ refresh: () => void }>('lights', { refresh: () => {} });
function onLedToggle() {
  bonus.setLed(!bonus.ledOn);
  lights.refresh();
}
function onLedColor(e: Event) {
  bonus.setLedColor((e.target as HTMLInputElement).value);
  lights.refresh();
}

const settings = useSettingsStore();
const referral = useReferralStore();
const bonus = useBonusStore();
/** Phone UI state lives in the bonus store so it survives view changes —
    the desk button, corner button, and held phone all share it. */
const held = computed({
  get: () => bonus.phoneHeld,
  set: (v: boolean) => { bonus.phoneHeld = v; },
});
const screen = ref<'pin' | 'locked' | 'home' | 'snake' | 'contacts' | 'call' | 'settings' | 'games' | 'brick' | 'flappy' | 'invaders' | 'pong' | 'frogger' | 'music'>('pin');
const unlocked = computed({
  get: () => bonus.phoneUnlocked,
  set: (v: boolean) => { bonus.phoneUnlocked = v; },
});
/** Live clock for the desk phone's screen (shown once unlocked). */
const { time: deskClock } = useNow();
const siteNameDraft = ref(settings.siteName);

/** What the theme is actually showing for a variable right now — the
    color pickers default to this until the visitor overrides it. */
function themeColor(name: string, fallback: string): string {
  const v = getComputedStyle(document.documentElement).getPropertyValue(name).trim();
  return /^#[0-9a-f]{6}$/i.test(v) ? v : fallback;
}
const effBg = computed(() => settings.bgColor ?? themeColor('--bg', '#0a0d16'));
const effText = computed(() => settings.textColor ?? themeColor('--ink', '#f2ecdf'));
const effAccent = computed(() => settings.accent ?? themeColor('--ember', '#d08a4e'));
const pinEntry = ref('');
const pinAttempts = ref(0);
const pinError = ref(false);

function pickUp() {
  held.value = true;
  pinEntry.value = '';
  pinError.value = false;
  if (unlocked.value) {
    // Reopening always lands back on the home screen.
    screen.value = 'home';
  } else if (screen.value !== 'locked' && screen.value !== 'home') {
    screen.value = 'pin';
  }
}
function putDown() {
  held.value = false;
  stopSnake();
  if (callTimer !== null) {
    clearTimeout(callTimer);
    callTimer = null;
  }
}

const phoneDialogEl = ref<HTMLElement | null>(null);
useModalA11y(phoneDialogEl, held, putDown);

function pressDigit(d: string) {
  if (screen.value !== 'pin' || pinEntry.value.length >= 4) return;
  pinError.value = false;
  pinEntry.value += d;
  if (pinEntry.value.length === 4) {
    setTimeout(checkPin, 220);
  }
}
function clearPin() {
  pinEntry.value = '';
  pinError.value = false;
}
function checkPin() {
  if (pinEntry.value === PIN) {
    unlocked.value = true;
    screen.value = 'home';
    pinEntry.value = '';
    return;
  }
  pinAttempts.value++;
  pinError.value = true;
  if (pinAttempts.value >= MAX_ATTEMPTS) {
    setTimeout(() => {
      screen.value = 'locked';
    }, 600);
  } else {
    setTimeout(() => {
      pinEntry.value = '';
      pinError.value = false;
    }, 600);
  }
}

/* ---------------- Snake ---------------- */
const SNAKE_COLS = 12;
const SNAKE_ROWS = 22;
const CELL = 20;
const snakeScore = ref(0);
const snakeState = ref<'ready' | 'playing' | 'over'>('ready');
const { high: snakeBest, maybeSave: maybeSaveSnake } = useHighScore('snake');
const snakeNewBest = ref(false);
let snake: { x: number; y: number }[] = [];
let dir = { x: 1, y: 0 };
let pendingDir = { x: 1, y: 0 };
let food = { x: 7, y: 8 };
let warpFood: { x: number; y: number } | null = null;
let warpUntil = 0;
let snakeTimer: number | null = null;
const canvasEl = ref<HTMLCanvasElement | null>(null);
let touchStart: { x: number; y: number } | null = null;

function stopSnake() {
  if (snakeTimer !== null) {
    clearInterval(snakeTimer);
    snakeTimer = null;
  }
}
function placeFood() {
  for (let i = 0; i < 200; i++) {
    const f = {
      x: Math.floor(Math.random() * SNAKE_COLS),
      y: Math.floor(Math.random() * SNAKE_ROWS),
    };
    if (!snake.some((s) => s.x === f.x && s.y === f.y)) {
      food = f;
      break;
    }
  }
  // Occasionally spawn a warp pellet (eat it to phase through walls)
  if (!warpFood && Math.random() < 0.22) {
    for (let i = 0; i < 200; i++) {
      const f = {
        x: Math.floor(Math.random() * SNAKE_COLS),
        y: Math.floor(Math.random() * SNAKE_ROWS),
      };
      if (
        !snake.some((s) => s.x === f.x && s.y === f.y) &&
        (f.x !== food.x || f.y !== food.y)
      ) {
        warpFood = f;
        break;
      }
    }
  }
}
function openSnake() {
  screen.value = 'snake';
  snakeState.value = 'ready';
  snakeScore.value = 0;
  snakeNewBest.value = false;
  nextTick(() => drawSnake());
}
function onPlayGame(game: 'snake' | 'brick' | 'flappy' | 'invaders' | 'pong' | 'frogger') {
  if (game === 'snake') openSnake();
  else screen.value = game;
}
function startSnake() {
  snake = [
    { x: 5, y: 8 },
    { x: 4, y: 8 },
    { x: 3, y: 8 },
  ];
  dir = { x: 1, y: 0 };
  pendingDir = { x: 1, y: 0 };
  snakeScore.value = 0;
  warpFood = null;
  warpUntil = 0;
  placeFood();
  snakeState.value = 'playing';
  stopSnake();
  drawSnake();
  snakeTimer = window.setInterval(tickSnake, 150);
}
function tickSnake() {
  dir = pendingDir;
  const head = { x: snake[0].x + dir.x, y: snake[0].y + dir.y };
  const warping = warpUntil > Date.now();
  const hitWall =
    head.x < 0 || head.y < 0 || head.x >= SNAKE_COLS || head.y >= SNAKE_ROWS;
  if (hitWall && warping) {
    // Phase through: wrap to the opposite edge
    head.x = (head.x + SNAKE_COLS) % SNAKE_COLS;
    head.y = (head.y + SNAKE_ROWS) % SNAKE_ROWS;
  }
  const dead =
    (hitWall && !warping) ||
    snake.some((s) => s.x === head.x && s.y === head.y);
  if (dead) {
    stopSnake();
    snakeState.value = 'over';
    snakeNewBest.value = maybeSaveSnake(snakeScore.value);
    drawSnake();
    return;
  }
  snake.unshift(head);
  if (head.x === food.x && head.y === food.y) {
    snakeScore.value++;
    placeFood();
  } else if (warpFood && head.x === warpFood.x && head.y === warpFood.y) {
    warpFood = null;
    warpUntil = Date.now() + 15000;
    snakeScore.value += 2;
  } else {
    snake.pop();
  }
  drawSnake();
}
function drawSnake() {
  const canvas = canvasEl.value;
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  if (!ctx) return;
  ctx.fillStyle = '#0d1410';
  ctx.fillRect(0, 0, SNAKE_COLS * CELL, SNAKE_ROWS * CELL);
  // food
  ctx.fillStyle = '#ff5d5d';
  ctx.beginPath();
  ctx.arc(
    food.x * CELL + CELL / 2,
    food.y * CELL + CELL / 2,
    CELL / 2 - 3,
    0,
    Math.PI * 2,
  );
  ctx.fill();
  // warp pellet
  if (warpFood) {
    ctx.fillStyle = '#b366ff';
    ctx.beginPath();
    ctx.arc(
      warpFood.x * CELL + CELL / 2,
      warpFood.y * CELL + CELL / 2,
      CELL / 2 - 5,
      0,
      Math.PI * 2,
    );
    ctx.fill();
    ctx.strokeStyle = '#fff';
    ctx.lineWidth = 1.5;
    ctx.stroke();
  }
  // snake (purple while warping; flashes green/purple when about to wear off)
  const now = Date.now();
  const warping = warpUntil > now;
  const expiring = warping && warpUntil - now < 3000;
  const showWarp = expiring ? Math.floor(now / 250) % 2 === 0 : warping;
  snake.forEach((s, i) => {
    ctx.fillStyle = showWarp ? '#b366ff' : i === 0 ? '#7ee787' : '#3fa34d';
    const p = 2;
    ctx.fillRect(s.x * CELL + p, s.y * CELL + p, CELL - p * 2, CELL - p * 2);
  });
  if (snakeState.value === 'ready') {
    ctx.fillStyle = 'rgba(13,20,16,0.72)';
    ctx.fillRect(0, 0, SNAKE_COLS * CELL, SNAKE_ROWS * CELL);
    ctx.fillStyle = '#d9f2dd';
    ctx.font = '600 17px Inter, system-ui, sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(
      isDesktop.value ? 'Press space to play' : 'Tap to play',
      (SNAKE_COLS * CELL) / 2,
      (SNAKE_ROWS * CELL) / 2,
    );
  } else if (snakeState.value === 'over') {
    ctx.fillStyle = 'rgba(13,20,16,0.72)';
    ctx.fillRect(0, 0, SNAKE_COLS * CELL, SNAKE_ROWS * CELL);
    ctx.fillStyle = '#d9f2dd';
    ctx.font = '600 17px Inter, system-ui, sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(
      `Score ${snakeScore.value}`,
      (SNAKE_COLS * CELL) / 2,
      (SNAKE_ROWS * CELL) / 2 - 12,
    );
    ctx.font = '500 13px Inter, system-ui, sans-serif';
    ctx.fillText(
      isDesktop.value ? 'Press space to retry' : 'Tap to retry',
      (SNAKE_COLS * CELL) / 2,
      (SNAKE_ROWS * CELL) / 2 + 16,
    );
    if (snakeNewBest.value) {
      ctx.fillStyle = '#f1c40f';
      ctx.font = '700 13px Inter, system-ui, sans-serif';
      ctx.fillText(
        '★ New best! ★',
        (SNAKE_COLS * CELL) / 2,
        (SNAKE_ROWS * CELL) / 2 + 38,
      );
    }
  }
}
function onSnakeTap() {
  if (snakeState.value !== 'playing') startSnake();
}
function steer(dx: number, dy: number) {
  if (snakeState.value !== 'playing') return;
  // No 180° reversals.
  if (dx === -dir.x && dy === -dir.y) return;
  if (dx === dir.x && dy === dir.y) return;
  pendingDir = { x: dx, y: dy };
}
function onTouchStart(e: TouchEvent) {
  const t = e.changedTouches && e.changedTouches[0];
  if (!t) return;
  touchStart = { x: t.clientX, y: t.clientY };
}
function onTouchEnd(e: TouchEvent) {
  if (!touchStart) return;
  const t = e.changedTouches && e.changedTouches[0];
  if (!t) { touchStart = null; return; }
  const dx = t.clientX - touchStart.x;
  const dy = t.clientY - touchStart.y;
  touchStart = null;
  if (Math.abs(dx) < 18 && Math.abs(dy) < 18) return;
  if (Math.abs(dx) > Math.abs(dy)) steer(dx > 0 ? 1 : -1, 0);
  else steer(0, dy > 0 ? 1 : -1);
}
function onKey(e: KeyboardEvent) {
  if (screen.value !== 'snake') return;
  if (e.key === 'ArrowUp') steer(0, -1);
  else if (e.key === 'ArrowDown') steer(0, 1);
  else if (e.key === 'ArrowLeft') steer(-1, 0);
  else if (e.key === 'ArrowRight') steer(1, 0);
  else if (e.key === ' ') {
    // Desktop: space starts (or restarts) the game.
    if (snakeState.value !== 'playing') {
      e.preventDefault();
      startSnake();
    }
  }
}

/* ---------------- Contacts ---------------- */
interface Contact {
  id: string;
  name: string;
  /** The punchline when they don't pick up. */
  note: string;
  special?: 'gray' | 'guy';
}
const contacts = computed<Contact[]>(() => {
  const list: Contact[] = [
    { id: 'gray', name: settings.siteName, note: '', special: 'gray' },
    { id: 'pizza', name: 'Pizza Palace', note: 'Nobody picks up. Rude.' },
    { id: 'blockbuster', name: 'Blockbuster Video', note: 'This number has been disconnected since 2013.' },
    { id: 'mom', name: 'Mom', note: "She'll call you back. She always does." },
    // He's always listed; what he says depends on his employment status.
    { id: 'guy', name: 'Match Guy', note: '', special: 'guy' },
    { id: 'tech', name: 'Tech Support', note: 'Have you tried turning it off and on again?' },
    { id: 'void', name: 'The Void', note: 'It stares back.' },
    { id: 'dentist', name: 'Dentist', note: 'You have 3 missed cleanings.' },
    { id: 'website', name: 'Your Current Website', note: "It doesn't answer. It just begs for a redesign." },
  ];
  return list.sort((a, b) => a.name.localeCompare(b.name));
});

const callContact = ref<Contact | null>(null);
const callStatus = ref<'calling' | 'connected' | 'noanswer'>('calling');
let callTimer: number | null = null;

function openContacts() {
  screen.value = 'contacts';
}
function startCall(c: Contact) {
  callContact.value = c;
  callStatus.value = 'calling';
  screen.value = 'call';
  if (callTimer !== null) clearTimeout(callTimer);
  if (c.special === 'gray') {
    // Gray Web Solutions always answers. The code is minted once per visit.
    callTimer = window.setTimeout(() => {
      if (!activeDiscountCode.value) activeDiscountCode.value = makeCode();
      callStatus.value = 'connected';
    }, 1400);
  } else if (c.special === 'guy') {
    // He answers either way. If he quit over the candle, he agrees to
    // come back — hang up so you can watch him walk in with it. If he's
    // still employed, he's at work and brushes you off.
    callTimer = window.setTimeout(() => {
      callStatus.value = 'connected';
      callTimer = window.setTimeout(() => {
        const quit = guyQuit.value;
        putDown();
        if (quit) matchGuy?.rehire();
      }, 1500);
    }, 1400);
  } else {
    callTimer = window.setTimeout(() => {
      callStatus.value = 'noanswer';
    }, 1600);
  }
}
function endCall() {
  if (callTimer !== null) {
    clearTimeout(callTimer);
    callTimer = null;
  }
  callContact.value = null;
  screen.value = 'contacts';
}

/* ---------------- Bonus code ---------------- */
function makeCode(): string {
  const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
  let s = '';
  for (let i = 0; i < 6; i++) {
    s += chars[Math.floor(Math.random() * chars.length)];
  }
  return `CURIOUS-${s}`;
}

function openSettingsDirect() {
  // From the floating settings shortcut on the main screen: skip the
  // PIN and land straight in the Settings app. Safe because the
  // shortcut only appears after the user already changed settings.
  pinEntry.value = '';
  pinError.value = false;
  held.value = true;
  screen.value = 'settings';
  siteNameDraft.value = settings.siteName;
}
function onPinKey(e: KeyboardEvent) {
  if (screen.value !== 'pin') return;
  if (/^[0-9]$/.test(e.key)) {
    pressDigit(e.key);
  } else if (e.key === 'Backspace') {
    pinEntry.value = pinEntry.value.slice(0, -1);
    pinError.value = false;
  }
}

onMounted(() => {
  if (props.shortcut) window.addEventListener('gs:open-phone-settings', openSettingsDirect);
  window.addEventListener('keydown', onPinKey);
});
onUnmounted(() => {
  window.removeEventListener('gs:open-phone-settings', openSettingsDirect);
  window.removeEventListener('keydown', onPinKey);
});

onUnmounted(() => {
  stopSnake();
  if (callTimer !== null) clearTimeout(callTimer);
});
</script>

<template>
  <!-- The phone on the desk — tappable. The desk slide is always mounted
       (CSS carousel), so this stays put. Off-desk, the corner button in
       App.vue opens the held phone instead. -->
  <button
    v-if="docked"
    class="desk-phone-btn"
    type="button"
    aria-label="Pick up the phone"
    @click="pickUp"
  >
    <svg viewBox="0 0 60 112">
      <rect x="2" y="2" width="56" height="108" rx="10" class="phone-body" />
      <rect x="7" y="12" width="46" height="88" rx="4" class="phone-screen" />
      <rect x="7" y="12" width="46" height="88" rx="4" class="phone-sheen" />
      <polygon points="14,12 30,12 18,100 7,100" class="phone-shine" />
      <rect x="23" y="15" width="14" height="4" rx="2" class="phone-island" />
      <rect x="58" y="30" width="3" height="14" rx="1.5" class="phone-button" />
      <circle cx="47" cy="24" r="3.2" class="phone-notif" />
      <text v-if="unlocked" x="30" y="62" text-anchor="middle" class="desk-clock">{{ deskClock }}</text>
    </svg>
  </button>

  <!-- Picked up: the phone in hand. Teleported to <body> so it can
       open from the main screen too — there the desk slide (and this
       component's on-desk button) is display:none. -->
  <Teleport to="body">
  <div
    v-if="held"
    ref="phoneDialogEl"
    class="phone-modal"
    role="dialog"
    aria-modal="true"
    aria-label="Chris's phone"
    tabindex="-1"
  >
    <div class="phone-backdrop" @click="putDown"></div>
    <div class="phone-device">
      <div class="phone-notch"></div>
      <div class="phone-screen-ui">
        <!-- PIN lock -->
        <div v-if="screen === 'pin'" class="scr scr-pin" :class="{ error: pinError }">
          <p class="pin-title">Enter PIN</p>
          <div class="pin-dots" aria-hidden="true">
            <span v-for="i in 4" :key="i" :class="{ on: pinEntry.length >= i }"></span>
          </div>
          <p v-if="pinError" class="pin-hint" role="alert">
            Wrong code. {{ MAX_ATTEMPTS - pinAttempts }} tries left.
          </p>
          <div class="pin-pad">
            <button v-for="n in 9" :key="n" type="button" @click="pressDigit(String(n))">
              {{ n }}
            </button>
            <button type="button" class="pin-clear" @click="clearPin" aria-label="Clear">C</button>
            <button type="button" @click="pressDigit('0')">0</button>
            <button type="button" class="pin-back" aria-hidden="true" tabindex="-1"></button>
          </div>
          <button type="button" class="phone-putdown" @click="putDown">Put it back</button>
        </div>

        <!-- Locked out -->
        <div v-else-if="screen === 'locked'" class="scr scr-locked">
          <svg class="locked-icon" viewBox="0 0 24 24" aria-hidden="true">
            <path
              d="M12 2 1 21h22L12 2z"
              fill="none"
              stroke="#e5484d"
              stroke-width="2"
              stroke-linejoin="round"
            />
            <line x1="12" y1="9" x2="12" y2="14" stroke="#e5484d" stroke-width="2" stroke-linecap="round" />
            <circle cx="12" cy="17" r="1.2" fill="#e5484d" />
          </svg>
          <p class="locked-title">Locked</p>
          <p class="locked-text">Too many attempts.</p>
          <button type="button" class="phone-putdown" @click="putDown">Put it back</button>
        </div>

        <!-- Home -->
        <div v-else-if="screen === 'home'" class="scr scr-home">
          <p class="home-time">{{ new Date().toLocaleTimeString('en-US', { hour: 'numeric', minute: '2-digit' }) }}</p>
          <div class="home-apps">
            <button type="button" class="app-icon" @click="screen = 'games'">
              <span class="app-glyph app-games" aria-hidden="true">🎮</span>
              Games
            </button>
            <button type="button" class="app-icon" @click="screen = 'music'">
              <span class="app-glyph app-music" aria-hidden="true">🎵</span>
              Graydio
            </button>
            <button type="button" class="app-icon" @click="openContacts">
              <span class="app-glyph app-contacts" aria-hidden="true"></span>
              Contacts
            </button>
            <button type="button" class="app-icon" @click="screen = 'settings'; siteNameDraft = settings.siteName">
              <span class="app-glyph app-settings" aria-hidden="true"></span>
              Settings
            </button>
          </div>
          <button type="button" class="phone-putdown" @click="putDown">Put it back</button>
        </div>

        <!-- Snake -->
        <div v-else-if="screen === 'snake'" class="scr scr-snake" @keydown="onKey" tabindex="0">
          <div class="snake-head">
            <button type="button" class="snake-back" @click="screen = 'games'; stopSnake();" aria-label="Back">‹</button>
            <span>Score {{ snakeScore }}</span>
            <span class="snake-best">Best {{ snakeBest }}</span>
          </div>
          <div
            class="snake-wrap"
            @click="onSnakeTap"
            @touchstart.passive="onTouchStart"
            @touchend.passive="onTouchEnd"
          >
            <canvas
              ref="canvasEl"
              :width="SNAKE_COLS * CELL"
              :height="SNAKE_ROWS * CELL"
            ></canvas>
          </div>
          <p class="snake-hint">{{ isDesktop ? 'Arrow keys to steer' : 'Swipe to steer' }}</p>
        </div>

        <!-- Games menu -->
        <div v-else-if="screen === 'games'" class="scr scr-games">
          <GamesMenu @play="onPlayGame" @back="screen = 'home'" />
        </div>

        <!-- Brick Breaker -->
        <div v-else-if="screen === 'brick'" class="scr scr-game">
          <BrickBreaker @back="screen = 'games'" />
        </div>

        <!-- Flappy Bird -->
        <div v-else-if="screen === 'flappy'" class="scr scr-game">
          <FlappyBird @back="screen = 'games'" />
        </div>

        <!-- Space Invaders -->
        <div v-else-if="screen === 'invaders'" class="scr scr-game">
          <SpaceInvaders @back="screen = 'games'" />
        </div>

        <!-- Pong -->
        <div v-else-if="screen === 'pong'" class="scr scr-game">
          <Pong @back="screen = 'games'" />
        </div>

        <!-- Frogger -->
        <div v-else-if="screen === 'frogger'" class="scr scr-game">
          <Frogger @back="screen = 'games'" />
        </div>

        <!-- Graydio -->
        <div v-else-if="screen === 'music'" class="scr scr-game">
          <MusicPlayer @back="screen = 'home'" />
        </div>

        <!-- Contacts -->
        <div v-else-if="screen === 'contacts'" class="scr scr-contacts">
          <div class="contacts-head">
            <button type="button" class="snake-back" @click="screen = 'home'" aria-label="Back">‹</button>
            <span>Contacts</span>
          </div>
          <ul class="contacts-list" data-lenis-prevent>
            <li v-for="c in contacts" :key="c.id">
              <button type="button" class="contact-row" @click="startCall(c)">
                <span class="contact-avatar" aria-hidden="true">{{ c.name.charAt(0) }}</span>
                <span class="contact-name">{{ c.name }}</span>
                <span class="contact-call" aria-hidden="true">Call</span>
              </button>
            </li>
          </ul>
          <button type="button" class="phone-putdown" @click="putDown">Put it back</button>
        </div>

        <!-- Settings -->
        <div v-else-if="screen === 'settings'" class="scr scr-settings">
          <div class="contacts-head">
            <button type="button" class="snake-back" @click="screen = 'home'" aria-label="Back">‹</button>
            <span>Settings</span>
          </div>
          <div class="set-scroll" data-lenis-prevent>
            <label class="set-row">
              <span class="set-name">Site name</span>
              <input
                v-model="siteNameDraft"
                class="set-text"
                type="text"
                maxlength="40"
                autocomplete="off"
                @change="settings.setSiteName(siteNameDraft)"
              />
            </label>
            <div class="set-group">
              <span class="set-name">Colors</span>
              <label class="set-row">
                <span class="set-name">Background</span>
                <input type="color" class="set-color" :value="effBg" @input="settings.setBgColor(($event.target as HTMLInputElement).value)" aria-label="Background color" />
              </label>
              <label class="set-row">
                <span class="set-name">Text</span>
                <input type="color" class="set-color" :value="effText" @input="settings.setTextColor(($event.target as HTMLInputElement).value)" aria-label="Text color" />
              </label>
            </div>
            <div class="set-group">
              <span class="set-name">Light / dark</span>
              <div class="set-btns">
                <button type="button" :class="{ on: settings.mode === 'auto' }" @click="settings.setMode('auto')">Auto</button>
                <button type="button" :class="{ on: settings.mode === 'light' }" @click="settings.setMode('light')">Light</button>
                <button type="button" :class="{ on: settings.mode === 'dark' }" @click="settings.setMode('dark')">Dark</button>
              </div>
            </div>
            <label class="set-row">
              <span class="set-name">Accent color</span>
              <input type="color" class="set-color" :value="effAccent" @input="settings.setAccent(($event.target as HTMLInputElement).value)" />
            </label>
            <div class="set-group">
              <span class="set-name">LED strip</span>
              <div class="set-btns">
                <button type="button" :class="{ on: bonus.ledOn }" @click="onLedToggle">{{ bonus.ledOn ? 'On' : 'Off' }}</button>
                <input type="color" class="set-color" :value="bonus.ledColor" @input="onLedColor" aria-label="LED color" />
              </div>
            </div>
            <button type="button" class="set-row set-toggle" @click="settings.toggleMirror()">
              <span class="set-name">Mirror site</span>
              <span class="set-switch" :class="{ on: settings.mirror }"><span class="set-knob"></span></span>
            </button>
            <button type="button" class="set-row set-toggle" @click="settings.toggleInvert()">
              <span class="set-name">Invert colors</span>
              <span class="set-switch" :class="{ on: settings.invert }"><span class="set-knob"></span></span>
            </button>
            <button type="button" class="set-row set-toggle" @click="settings.toggleSandwich()">
              <span class="set-name">Sandwich mode</span>
              <span class="set-switch" :class="{ on: settings.sandwich }"><span class="set-knob"></span></span>
            </button>
            <button type="button" class="set-row set-toggle" @click="settings.toggleNoCss()">
              <span class="set-name">No CSS <em>unstyled HTML</em></span>
              <span class="set-switch" :class="{ on: settings.noCss }"><span class="set-knob"></span></span>
            </button>
            <button type="button" class="set-reset" @click="settings.resetAll(); siteNameDraft = settings.siteName">Reset everything</button>
            <p class="set-note">All toys, no consequences. A refresh restores the defaults.</p>
          </div>
          <button type="button" class="phone-putdown" @click="putDown">Put it back</button>
        </div>

        <!-- Call -->
        <div v-else-if="screen === 'call'" class="scr scr-call">
          <p class="call-name">{{ callContact?.name }}</p>
          <p v-if="callStatus === 'calling'" class="call-status">Calling…</p>
          <div v-else-if="callStatus === 'connected' && callContact?.special === 'gray'" class="call-code">
            <p class="call-thanks">Thanks for calling {{ settings.siteName }}!</p>
            <p v-if="referral.active" class="call-code-note">I love your curiosity and puzzle skills, but you're already set to get your 10% off discount!</p>
            <template v-else>
              <p class="call-code-value">{{ activeDiscountCode }}</p>
              <p class="call-code-note">Mention it in the contact form for <strong>10% off</strong> your new website.</p>
            </template>
          </div>
          <p v-else-if="callStatus === 'connected'" class="call-status">
            {{
              callContact?.special === 'guy' && !guyQuit
                ? '“I’m at work — call me back later.”'
                : '“Fine. I’ll come back.”'
            }}
          </p>
          <p v-else class="call-status">{{ callContact?.note }}</p>
          <button
            v-if="!(callStatus === 'connected' && callContact?.special === 'guy')"
            type="button"
            class="call-end"
            @click="endCall"
            aria-label="End call"
          >End</button>
        </div>
      </div>
    </div>
  </div>
  </Teleport>
</template>

<style scoped>
/* ---- on the desk ---- */
.desk-phone-btn {
  position: absolute;
  z-index: 845;
  right: calc(28px - var(--desk-pr));
  top: calc(var(--desk-h) * 0.735);
  width: 88px;
  padding: 6px;
  border: 1px solid #5a1210;
  border-radius: 18px;
  /* Seal-red case around the near-black phone, so it reads on the
     desk in both themes instead of vanishing into the wood. */
  background: #7a1819;
  box-shadow:
    0 10px 24px rgba(0, 0, 0, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.22);
  cursor: pointer;
  transform: rotate(-10deg);
  opacity: 1;
  transition: transform 0.25s ease;
}
.desk-phone-btn:hover {
  transform: rotate(-10deg) scale(1.06);
}
.desk-phone-btn svg {
  width: 100%;
  height: auto;
  display: block;
  overflow: visible;
}
.desk-phone-btn .desk-clock {
  font-size: 10px;
  font-weight: 600;
  fill: #e8e4da;
  font-family: inherit;
}
.phone-body {
  fill: #15171b;
  stroke: rgba(0, 0, 0, 0.6);
  stroke-width: 1.5;
}
.phone-screen {
  fill: #232c38;
}
.phone-sheen {
  fill: var(--led, #2f6bff);
  opacity: 0;
  transition: opacity 0.8s ease;
}
.phone-shine {
  fill: rgba(255, 255, 255, 0.07);
}
.phone-island {
  fill: #07090b;
}
.phone-button {
  fill: #2b3038;
}
.phone-notif {
  fill: #5aa9ff;
  animation: notif-pulse 2.8s ease-in-out infinite;
}
@keyframes notif-pulse {
  0%, 100% { opacity: 0.55; }
  50% { opacity: 1; }
}
html[data-theme='dark'] .phone-sheen {
  opacity: 0.3;
}
html[data-theme='dark'] .desk-phone-btn {
  opacity: 1;
}
html[data-blacklight='on'] .desk-phone-btn {
  opacity: 0.55;
}

/* ---- picked-up modal ---- */
.phone-modal {
  /* Fixed, not absolute: the phone can be picked up from the main
     screen too (via the settings shortcut), where its desk slide is
     display:none. */
  position: fixed;
  inset: 0;
  z-index: 1600;
  display: grid;
  place-items: center;
  padding: 1.25rem;
}
.phone-backdrop {
  position: absolute;
  inset: 0;
  background: rgba(5, 6, 8, 0.72);
  backdrop-filter: blur(3px);
}
.phone-device {
  position: relative;
  width: min(300px, 84vw);
  aspect-ratio: 300 / 620;
  background: #101216;
  border-radius: 2.4rem;
  /* Seal-red case, same as the docked phone on the desk. */
  border: 3px solid #7a1819;
  box-shadow: 0 30px 80px rgba(0, 0, 0, 0.6), 0 0 0 1px #5a1210;
  padding: 0.9rem;
  animation: phone-rise 0.35s cubic-bezier(0.22, 1, 0.36, 1);
}
@keyframes phone-rise {
  from { transform: translateY(26px) scale(0.96); opacity: 0; }
  to { transform: none; opacity: 1; }
}
.phone-notch {
  position: absolute;
  top: 1.55rem;
  left: 50%;
  transform: translateX(-50%);
  width: 84px;
  height: 20px;
  background: #05070a;
  border-radius: 999px;
  z-index: 2;
}
.phone-screen-ui {
  position: relative;
  width: 100%;
  height: 100%;
  background: #0b0e13;
  border-radius: 1.7rem;
  overflow: hidden;
  color: #e8ecf3;
}
.scr {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 3.2rem 1.1rem 1.1rem;
}
.phone-putdown {
  margin-top: auto;
  background: none;
  border: 0;
  color: #8b93a5;
  font-size: 0.8rem;
  cursor: pointer;
  padding: 0.6rem;
}

/* PIN */
.pin-title {
  font-size: 1.05rem;
  font-weight: 600;
  margin: 0 0 1rem;
}
.pin-dots {
  display: flex;
  gap: 0.7rem;
  margin-bottom: 0.9rem;
}
.pin-dots span {
  width: 13px;
  height: 13px;
  border-radius: 50%;
  border: 1.5px solid #5a6376;
}
.pin-dots span.on {
  background: #5aa9ff;
  border-color: #5aa9ff;
}
.scr-pin.error .pin-dots span {
  border-color: #ff6b6b;
}
.pin-hint {
  font-size: 0.78rem;
  color: #8b93a5;
  margin: 0 0 1.2rem;
  min-height: 1.1em;
}
.scr-pin.error .pin-hint {
  color: #ff8f8f;
}
.pin-pad {
  display: grid;
  grid-template-columns: repeat(3, 64px);
  gap: 0.55rem;
  justify-content: center;
}
.pin-pad button {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 1px solid #2c313a;
  background: #141821;
  color: #e8ecf3;
  font-size: 1.25rem;
  cursor: pointer;
}
.pin-pad button:active {
  background: #232a38;
}
.pin-clear {
  font-size: 0.95rem !important;
  color: #8b93a5 !important;
}
.pin-back {
  visibility: hidden;
}

/* Locked */
.scr-locked {
  justify-content: center;
  gap: 0.8rem;
}
.locked-icon {
  width: 44px;
  height: 44px;
}
.locked-title {
  font-size: 1.4rem;
  font-weight: 700;
  margin: 0;
  color: #ff8f8f;
}
.locked-text {
  font-size: 0.9rem;
  color: #8b93a5;
  text-align: center;
  margin: 0 0 1rem;
  max-width: 20ch;
}

/* Home */
.scr-home {
  padding-top: 4rem;
}
.home-time {
  font-size: 2rem;
  font-weight: 300;
  margin: 0 0 2rem;
}
.home-apps {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1.6rem;
  max-width: 100%;
}
.app-icon {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.45rem;
  background: none;
  border: 0;
  color: #c6cdd9;
  font-size: 0.75rem;
  cursor: pointer;
}
.app-glyph {
  width: 58px;
  height: 58px;
  border-radius: 15px;
  display: block;
}
.app-contacts {
  background: linear-gradient(135deg, #3a2b12, #b07d2b);
  position: relative;
}
.app-games {
  background: linear-gradient(135deg, #2a1a3a, #6b2f9e);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
}
.app-music {
  background: linear-gradient(135deg, #3a1a1a, #b03a3a);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
}
.app-contacts::after {
  content: '';
  position: absolute;
  left: 19px;
  top: 12px;
  width: 20px;
  height: 26px;
  border-radius: 4px;
  background: #f3e3c2;
  box-shadow: 0 0 0 2.5px #8a6420;
}
.app-settings {
  background: linear-gradient(135deg, #2a2f3a, #4a5568);
  position: relative;
}
.app-settings::after {
  content: '';
  position: absolute;
  left: 19px;
  top: 14px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 3px solid #c6cdd9;
  border-top-color: transparent;
  transform: rotate(45deg);
}
.app-settings::before {
  content: '';
  position: absolute;
  left: 24px;
  top: 17px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #8a6420;
  box-shadow: 0 13px 0 -1px #8a6420;
  z-index: 1;
}

/* Snake */
.scr-snake {
  padding-top: 3rem;
}
/* Games */
.scr-games,
.scr-game {
  padding-top: 3rem;
  height: 100%;
  display: flex;
  flex-direction: column;
}
.scr-game > * {
  flex: 1;
  min-height: 0;
}
.snake-head {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  width: 100%;
  margin-bottom: 0.6rem;
  font-size: 0.9rem;
  color: #c6cdd9;
}
.snake-back {
  background: none;
  border: 0;
  color: #c6cdd9;
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0 0.4rem;
}
.snake-best {
  color: #8b93a5;
  font-size: 0.85em;
}
.snake-wrap {
  border-radius: 0.6rem;
  overflow: hidden;
  border: 1px solid #232a38;
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
}
.snake-wrap canvas {
  display: block;
  width: 240px;
  height: 440px;
}
.snake-hint {
  font-size: 0.75rem;
  color: #8b93a5;
  margin: 0.7rem 0 0;
}

/* Contacts */
.scr-contacts {
  padding-top: 3rem;
}
.contacts-head {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  width: 100%;
  margin-bottom: 0.6rem;
  font-size: 0.95rem;
  font-weight: 600;
  color: #e8ecf3;
}
.contacts-list {
  list-style: none;
  margin: 0;
  padding: 0;
  width: 100%;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}
.contact-row {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  width: 100%;
  padding: 0.5rem 0.4rem;
  background: none;
  border: 0;
  border-bottom: 1px solid #1a2030;
  color: #e8ecf3;
  cursor: pointer;
  text-align: left;
}
.contact-row:active {
  background: #141a26;
}
.contact-avatar {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  background: #232c38;
  color: #9fb4d8;
  display: grid;
  place-items: center;
  font-weight: 600;
  font-size: 0.95rem;
  flex: none;
}
.contact-name {
  font-size: 0.9rem;
  flex: 1;
}
.contact-call {
  font-size: 0.72rem;
  color: #5aa9ff;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

/* Call */
.scr-call {
  justify-content: center;
  gap: 0.7rem;
  text-align: center;
}
.scr-settings {
  padding-top: 3rem;
}
.set-scroll {
  width: 100%;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0.55rem;
  padding-bottom: 0.5rem;
}
.set-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.7rem;
  width: 100%;
  padding: 0.55rem 0.4rem;
  background: none;
  border: 0;
  border-bottom: 1px solid #1a2030;
  color: #e8ecf3;
  font-size: 0.85rem;
  text-align: left;
}
button.set-row {
  cursor: pointer;
}
button.set-row:active {
  background: #141a26;
}
.set-name {
  font-weight: 600;
}
.set-name em {
  display: block;
  font-style: normal;
  font-weight: 400;
  font-size: 0.7rem;
  color: #8b93a5;
}
.set-text {
  width: 130px;
  background: #0d1410;
  border: 1px solid #2f6b3a;
  border-radius: 0.5rem;
  color: #7ee787;
  font-size: 0.8rem;
  padding: 0.35rem 0.5rem;
}
.set-group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  padding: 0.55rem 0.4rem;
  border-bottom: 1px solid #1a2030;
}
.set-btns {
  display: flex;
  gap: 0.4rem;
  align-items: center;
}
.set-btns button {
  flex: 1;
  background: #141a26;
  border: 1px solid #232c38;
  border-radius: 999px;
  color: #c6cdd9;
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.4rem 0.2rem;
  cursor: pointer;
}
.set-btns button.on {
  background: #0d1410;
  border-color: #2f6b3a;
  color: #7ee787;
}
.set-color {
  width: 44px;
  height: 30px;
  border: 1px solid #232c38;
  border-radius: 0.5rem;
  background: none;
  padding: 2px;
  cursor: pointer;
}
.set-switch {
  width: 46px;
  height: 26px;
  border-radius: 999px;
  background: #232c38;
  position: relative;
  flex: none;
  transition: background 0.2s ease;
}
.set-switch.on {
  background: #2f6b3a;
}
.set-knob {
  position: absolute;
  top: 3px;
  left: 3px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #c6cdd9;
  transition: left 0.2s ease;
}
.set-switch.on .set-knob {
  left: 23px;
  background: #7ee787;
}
.set-reset {
  margin-top: 0.4rem;
  background: none;
  border: 1px solid #5a2323;
  border-radius: 999px;
  color: #e88;
  font-size: 0.78rem;
  font-weight: 600;
  padding: 0.5rem;
  cursor: pointer;
}
.set-note {
  margin: 0.2rem 0 0;
  font-size: 0.7rem;
  color: #8b93a5;
  text-align: center;
  line-height: 1.5;
}
.call-name {

  font-size: 1.3rem;
  font-weight: 600;
  margin: 0;
}
.call-status {
  font-size: 0.9rem;
  color: #8b93a5;
  margin: 0;
  max-width: 24ch;
  line-height: 1.5;
}
.call-code {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.7rem;
}
.call-thanks {
  font-size: 0.95rem;
  color: #e8ecf3;
  margin: 0;
}
.call-code-value {
  font-family: ui-monospace, monospace;
  font-size: 1.25rem;
  letter-spacing: 0.08em;
  color: #7ee787;
  background: #0d1410;
  border: 1px dashed #2f6b3a;
  border-radius: 0.7rem;
  padding: 0.7rem 0.9rem;
  margin: 0;
}
.call-code-note {
  font-size: 0.78rem;
  color: #8b93a5;
  margin: 0;
  max-width: 26ch;
  line-height: 1.5;
}
.call-end {
  margin-top: 1.2rem;
  width: 64px;
  height: 64px;
  border-radius: 50%;
  border: 0;
  background: #c92a2a;
  color: #fff;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
}
.call-end:active {
  background: #a61e1e;
}

@media (max-width: 640px) {
  .desk-phone-btn {
    right: calc(4px - var(--desk-pr));
    top: calc(var(--desk-h) * 0.72);
    width: 68px;
    padding: 5px;
    border-radius: 15px;
  }
}
@media (prefers-reduced-motion: reduce) {
  .phone-notif,
  .phone-device {
    animation: none;
  }
}
</style>
