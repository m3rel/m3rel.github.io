<script setup>
import { ref } from 'vue'
import { marked } from 'marked'

import kleedje from '@/assets/photos/recipes/kleedje.png'
import whisk from '@/assets/photos/recipes/mix.png'
import apple from '@/assets/photos/recipes/apple.png'

const images = import.meta.glob('@/content/recipes/*.png', {
  eager: true,
  import: 'default',
})
const texts = import.meta.glob('@/content/recipes/*.{md,txt}', {
  eager: true,
  query: '?raw', // give me the text inside the file
  import: 'default',
})

//turn them into list
const recipes = Object.entries(texts).map(([path, text]) => {
  const fileName = path.split('/').pop() // "tomato-soup.md"
  const name = fileName.replace(/\.(md|txt)$/, '') // "tomato-soup"

  return {
    title: name.replaceAll('-', ' '), // "tomato soup"
    html: marked.parse(text, { breaks: true }), // Markdown → HTML
    image: images[path.replace(/\.(md|txt)$/, '.png')],
  }
})

function randomFrom(list) {
  return list[Math.floor(Math.random() * list.length)]
}

const currentRecipe = ref(randomFrom(recipes))

function refresh() {
  // leave out the current one, so you always get a new recipe
  const others = recipes.filter((r) => r.title !== currentRecipe.value.title)
  if (others.length > 0) {
    currentRecipe.value = randomFrom(others)
  }
}
</script>

<template>
  <div v-if="currentRecipe" class="container">
    <div class="left">
      <h2>{{ currentRecipe.title }}</h2>
      <div class="table">
        <img class="kleedje" :src="kleedje" alt="" />
        <img class="dish" :src="currentRecipe.image" :alt="currentRecipe.title" />
      </div>
    </div>

    <div class="right">
      <div class="tools">
        <button @click="refresh" aria-label="Show another recipe">
          <img :src="whisk" alt="" />
        </button>
        <img :src="apple" alt="" />
      </div>
      <div class="paper">
        <div class="text" v-html="currentRecipe.html"></div>
      </div>
    </div>
  </div>

  <p v-else>No recipes yet!</p>
</template>

<style scoped>
.container {
  display: flex;
  flex-wrap: wrap; /* stacks the columns on small screens */
  gap: 5%;
  padding: 5%
}

.left {
  flex: 3;
  min-width: 300px;
  text-align: center;
}
.right {
  flex: 2;
  min-width: 300px;
}

h2::first-letter {
  text-transform: uppercase;
}

/* the dish is placed on top of the tablecloth */
.table {
  position: relative;
  margin-top: 20%;
}
.kleedje {
  display: block;
  width: 100%;
}
.dish {
  position: absolute;
  width: 85%;
  left: 3%;
  bottom: 25%;
}

.tools {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
}

.tools img {
  height: 60px;
}

.tools button {
  background: none;
  border: none;
  cursor: pointer;
}
.tools button:hover img {
  transform: rotate(20deg);
}

.paper {
  aspect-ratio: 2 / 3;
  background: url('@/assets/photos/recipes/paper.jpg') center / 100% 100%;
  padding: 15% 8% 8% 18%; /* keeps text clear of holes and margin */
  box-sizing: border-box;
}
.text {
  height: 100%;
  overflow-y: auto;
} /* long recipes scroll */
</style>
