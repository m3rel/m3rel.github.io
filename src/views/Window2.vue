<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

// ------------------------ import photos -----------------------------------
import window from '@/assets/photos/window/window3.png'
import kleedje from '@/assets/photos/window/kleedje.png'

import catsleep1 from '@/assets/photos/window/catsleep1.png'
import catsleep2 from '@/assets/photos/window/catsleep2.png'
import catsleep3 from '@/assets/photos/window/catsleep3.png'

import star1 from '@/assets/photos/window/star1.png'
import star2 from '@/assets/photos/window/star2.png'
import star3 from '@/assets/photos/window/star3.png'
import star4 from '@/assets/photos/window/star4.png'

// --------------------------- star animation ------------------------------
const stars = [star1, star2, star3, star4]
const currentStarIndex = ref(0)
let timer

function play() {
  stars.forEach((src) => {
    new Image().src = src
  })

  timer = setInterval(() => {
    currentStarIndex.value = (currentStarIndex.value + 1) % stars.length
  }, 200)
}

function stop() {
  clearInterval(timer)
  timer = null
  currentStarIndex.value = 0
}

// --------------------------- cat animation -------------------------
const catFrames = [catsleep1, catsleep2, catsleep3]
const catOrder = [0, 1, 2, 1]
const catStep = ref(0)

let catTimer = null

const currentCat = computed(() => catFrames[catOrder[catStep.value]])

onMounted(() => {
  ;[...catFrames].forEach((src) => {
    new Image().src = src
  })

  catTimer = setInterval(() => {
    catStep.value = (catStep.value + 1) % catOrder.length
  }, 500)
})
</script>

<template>
  <div class="container">
    <div class="nightsky">
      <img class="star" :src="stars[currentStarIndex]" @mouseenter="play" @mouseleave="stop" />
    </div>

    <img class="window" :src="window" alt="window" />

    <img class="kleedje" :src="kleedje" alt="kleedje" />

    <img class="cat" :src="currentCat" alt="catsleep" />
  </div>
</template>

<style scoped>
.container {
  position: relative;
  width: 100%;
}

.window {
  //visibility: hidden;
  position: relative;
  display: block;
  width: 100%;
  z-index: 2;
  pointer-events: none;
}

.nightsky {
  position: absolute;
  background-color: #001f47;

  top: 0;
  bottom: 0;
  left: 0;
  right: 0;

  z-index: 0;
}

.star {
  position: absolute;
  top: 20%;
  left: 40%;
  transform: translate(-50%, -50%) scale(0.1); /* one factor for every frame */
  filter: brightness(0) invert(1) saturate(8);
}

.kleedje {
  position: absolute;
  z-index: 3;
  width: 40%;
  bottom: 5%;
  left: 5%;
}

.cat {
  position: absolute;
  z-index: 4;
  width: 30%;
  bottom: 6%;
  left: 15%;
}
</style>
