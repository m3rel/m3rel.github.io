<script setup>
import { ref, computed, onBeforeUnmount, onMounted, watch } from 'vue'
import star1 from '@/assets/photos/window/star1.png'
import star2 from '@/assets/photos/window/star2.png'
import star3 from '@/assets/photos/window/star3.png'
import star4 from '@/assets/photos/window/star4.png'
import window from '@/assets/photos/window/window3.png'

import catsleep1 from '@/assets/photos/window/catsleep1.png'
import catsleep2 from '@/assets/photos/window/catsleep2.png'
import catsleep3 from '@/assets/photos/window/catsleep3.png'

import catawake from '@/assets/photos/window/catawake.png'

import praatwolk from '@/assets/photos/window/praatwolk.png'

import z1 from '@/assets/photos/window/zzz/z1.png'
import z2 from '@/assets/photos/window/zzz/z2.png'
import z3 from '@/assets/photos/window/zzz/z3.png'
import z4 from '@/assets/photos/window/zzz/z4.png'
import z5 from '@/assets/photos/window/zzz/z5.png'
import z6 from '@/assets/photos/window/zzz/z6.png'

import kleedje from '@/assets/photos/window/kleedje.png'

const frames = [star1, star2, star3, star4]
const frameIndex = ref(0)
const currentFrame = computed(() => frames[frameIndex.value])

const FRAME_MS = 100
let timer = null
let direction = 1

function play() {
  startStrokes()

  if (timer) return
  timer = setInterval(() => {
    const next = frameIndex.value + direction

    if (next >= frames.length - 1) direction = -1 // reached the last frame, go back
    if (next <= 0) direction = 1 // reached the first frame, go forward

    frameIndex.value = next
  }, FRAME_MS)
}

function stop() {
  stopStrokes()

  clearInterval(timer)
  timer = null
  direction = 1
  frameIndex.value = 0
}

// preload so the first loop doesn't flicker
frames.forEach((src) => {
  new Image().src = src
})

onBeforeUnmount(() => clearInterval(timer))

// ---------- strokesssss animation ---------------------------------------------------------
const modules = import.meta.glob('@/assets/photos/window/s[0-9]*.png', {
  eager: true,
  import: 'default',
})
const sources = Object.values(modules)

const SPAWN_MS = 20
const LIFE_MS = 800
const X_STEP = 0.5
const SCATTER = 5 // how far strokes can stray from the wave, in % (0 = exact line)
const WAVE_AMP = 10 // wave height in % of the glass height
const WAVE_CYCLES = 2 // how many full waves fit across the window
const BASE_ANGLE = 40 // angle your PNG strokes already have (degrees, clockwise from horizontal)

const boxRef = ref(null)

const live = ref([]) // strokes currently shown
let nextId = 0
let x = 0
let spawnTimer = null
const timeouts = new Set()

function spawn() {
  const id = nextId++
  const src = sources[Math.floor(Math.random() * sources.length)]

  const k = (2 * Math.PI * WAVE_CYCLES) / 100
  const waveY = 40 + WAVE_AMP * Math.sin(k * x)

  // scatter around the wave
  const y = waveY + (Math.random() - 0.5) * 2 * SCATTER
  const sx = x + (Math.random() - 0.5) * X_STEP * 3 // also a bit sideways

  const el = boxRef.value?.$el
  const hOverW = el ? el.clientHeight / el.clientWidth : 0.7
  const slope = WAVE_AMP * k * Math.cos(k * x) * hOverW
  const rot = (Math.atan(slope) * 180) / Math.PI - BASE_ANGLE + (Math.random() - 0.5) * 8

  live.value.push({ id, src, x: sx, y, rot })

  const t = setTimeout(() => {
    live.value = live.value.filter((s) => s.id !== id)
    timeouts.delete(t)
  }, LIFE_MS)
  timeouts.add(t)

  x += X_STEP
  if (x > 100) x = 0
}

function startStrokes() {
  if (spawnTimer) return
  x = 30 // start at the left each time
  spawn() // spawn the first stroke right away
  spawnTimer = setInterval(spawn, SPAWN_MS)
}

function stopStrokes() {
  clearInterval(spawnTimer)
  spawnTimer = null // strokes already on screen fade out by themselves
}

// ---------- sleeping cat ----------
const catFrames = [catsleep1, catsleep2, catsleep3]
const catOrder = [0, 1, 2, 1] // 1 → 2 → 3 → 2, like breathing
const catStep = ref(0)

const isAwake = ref(false)
const currentCat = computed(() => (isAwake.value ? catawake : catFrames[catOrder[catStep.value]]))

const CAT_MS = 500 // bigger = slower
let catTimer = null

onMounted(() => {
  ;[...catFrames, catawake].forEach((src) => {
    new Image().src = src
  })
  catTimer = setInterval(() => {
    catStep.value = (catStep.value + 1) % catOrder.length
  }, CAT_MS)
})

onBeforeUnmount(() => clearInterval(catTimer))

// ---------- zzz ----------
const zFrames = [z1, z2, z3, z4, z5, z6]
const Z_SPAWN_MS = 600 // time between z's

const zzz = ref([])
let zId = 0
let zTimer = null

function spawnZ() {
  const id = zId++
  const src = zFrames[id % zFrames.length] // z1 to z6, then repeat
  zzz.value = [...zzz.value.slice(-5), { id, src }]
}

function removeZ(id) {
  zzz.value = zzz.value.filter((z) => z.id !== id)
}

function startZ() {
  clearInterval(zTimer)
  spawnZ()
  zTimer = setInterval(spawnZ, Z_SPAWN_MS)
}

function stopZ() {
  clearInterval(zTimer)
  zzz.value = [] // remove the z's right away
}

// ---------- praatwolk ----------
const messages = ['bro.....', 'ohmygod', 'yep', 'shut the fuck up']
const message = ref('')

watch(isAwake, (awake) => {
  if (!awake) return
  // don't pick the same line twice in a row
  const options = messages.filter((m) => m !== message.value)
  message.value = options[Math.floor(Math.random() * options.length)]
})

watch(isAwake, (awake) => (awake ? stopZ() : startZ()))
onMounted(startZ)
onBeforeUnmount(() => clearInterval(zTimer))

onBeforeUnmount(() => {
  clearInterval(spawnTimer)
  timeouts.forEach(clearTimeout)
})
</script>

<template>
  <div class="scene">
    <TransitionGroup ref="boxRef" name="dash" tag="div" class="strokes">
      <img
        v-for="s in live"
        :key="s.id"
        class="dash"
        :src="s.src"
        :style="{ left: s.x + '%', top: s.y + '%', '--rot': s.rot + 'deg' }"
        alt=""
      />
    </TransitionGroup>

    <div class="glass-bg">
      <div class="star-box" @mouseenter="play" @mouseleave="stop">
        <img class="star" :src="currentFrame" alt="star" />
      </div>
    </div>

    <img class="window" :src="window" alt="window" />
    <img class="kleedje" :src="kleedje" alt="kleedje" />
    <img
      class="cat"
      :src="currentCat"
      :alt="isAwake ? 'awake cat' : 'sleeping cat'"
      @mouseenter="isAwake = true"
      @mouseleave="isAwake = false"
    />

    <div v-if="isAwake" class="bubble">
      <img class="bubble-img" :src="praatwolk" alt="" />
      <span class="bubble-text">{{ message }}</span>
    </div>

    <div class="zzz">
      <img
        v-for="z in zzz"
        :key="z.id"
        class="z"
        :src="z.src"
        alt=""
        @animationend="removeZ(z.id)"
      />
    </div>
  </div>
</template>

<style scoped>
.scene {
  position: relative;
  width: 100%; /* was 600px; use 100vw if a parent adds padding */
}

.window {
  position: relative;
  z-index: 2;
  display: block;
  width: 100%;
  pointer-events: none;
}

.star-box {
  position: absolute;
  z-index: 1;
  top: 20%; /* star position in the window */
  left: 40%;
  width: 12%; /* hover area only, no longer sets the star size */
  aspect-ratio: 1;
  transform: translate(-50%, -50%);
}

.star {
  position: absolute;
  top: 50%;
  left: 50%;
  max-width: none; /* keep each frame at its own natural size */
  max-height: none;
  transform: translate(-50%, -50%) scale(0.1); /* one factor for every frame */
  filter: brightness(0) invert(1) saturate(8);
}

.glass-bg {
  position: absolute;
  z-index: 0;
  top: 5%; /* adjust to the glass area */
  left: 10%;
  right: 10%;
  bottom: 10%;
  background: #000;
}

.strokes {
  position: absolute;
  z-index: 1;
  inset: 10%; /* glass area */
  overflow: hidden;
  filter: brightness(0) invert(1) saturate(8);
  pointer-events: none; /* let hover reach the star underneath */
}

.dash {
  position: absolute;
  max-width: none;
  transform: translate(-50%, -50%) rotate(var(--rot)) scale(0.15);
}

.dash-enter-active,
.dash-leave-active {
  transition: opacity 0.2s;
}
.dash-enter-from,
.dash-leave-to {
  opacity: 0;
}

.kleedje {
  position: absolute;
  z-index: 3; /* above the window */
  bottom: 8%; /* bigger = higher */
  left: 30%; /* left / right */
  width: 35%; /* size */
  transform: translateX(-50%);
  pointer-events: none;
}

.cat {
  position: absolute;
  z-index: 4; /* above the kleedje */
  bottom: 8%; /* where the cat's bottom edge sits */
  left: 34%;
  width: 25%;
  transform: translateX(-50%);
  pointer-events: auto;
}

.cat.awake {
  width: 22%; /* adjust to match */
}

.zzz {
  position: absolute;
  z-index: 5;
  left: 44%; /* where the z's start */
  bottom: 23%; /* bigger = higher */
  width: 20%; /* how far they travel sideways */
  height: 10%; /* how far they travel up */
  pointer-events: none;
}

.z {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 15%; /* size of the z's */
  opacity: 0;
  animation: float-z 2.5s linear forwards; /* bigger time = slower */
}
@keyframes float-z {
  0% {
    left: 0;
    bottom: 0;
    opacity: 0;
  }
  20% {
    opacity: 1;
  }
  70% {
    opacity: 1;
  }
  100% {
    left: 100%;
    bottom: 100%;
    opacity: 0;
  }
}

.bubble {
  position: absolute;
  z-index: 6;
  left: 45%; /* left / right */
  bottom: 25%; /* bigger = higher */
  width: 50%; /* size of the cloud */
  container-type: inline-size; /* lets the text scale with the cloud */
  pointer-events: none;
}

.bubble-img {
  display: block;
  width: 100%;
}

.bubble-text {
  position: absolute;
  top: 45%; /* text position inside the cloud */
  left: 50%;
  width: 70%; /* where the text wraps */
  transform: translate(-50%, -50%);
  text-align: center;
  font-size: 8cqw; /* 8% of the cloud's width */
  line-height: 1.2;
  color: #000;
}
</style>