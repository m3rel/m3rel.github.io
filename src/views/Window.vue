<script setup>
import { ref, computed, onBeforeUnmount, onMounted } from 'vue'
import star1 from '@/assets/photos/window/star1.png'
import star2 from '@/assets/photos/window/star2.png'
import star3 from '@/assets/photos/window/star3.png'
import star4 from '@/assets/photos/window/star4.png'
import window from '@/assets/photos/window/window2.png'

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
const WAVE_AMP = 18 // wave height in % of the glass height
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
  const waveY = 70 + WAVE_AMP * Math.sin(k * x)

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
  top: 30%; /* star position in the window */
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
  top: 10%; /* adjust to the glass area */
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
</style>