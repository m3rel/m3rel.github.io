<script setup>
import { onMounted, onBeforeUnmount } from 'vue'
import panoramaBg from '@/assets/photos/room/blue_jpeg.jpg'

onMounted(() => {
  const container = document.getElementById('panorama-container')
  if (!container) return

  const ORIGINAL_IMAGE_WIDTH = 12441
  const ORIGINAL_IMAGE_HEIGHT = 2605
  const ORIGINAL_IMAGE_RATIO = ORIGINAL_IMAGE_WIDTH / ORIGINAL_IMAGE_HEIGHT

  const hotspots = [
    ['hotspot-logout', 0.07, 0.6, 646, 268],
    ['welcome-title', 0.17, 0.1],
    ['hotspot-books', 0.275, 0.34, 612, 437],
    ['hotspot-music', 0.3715, 0.68, 576, 579],
    ['hotspot-series', 0.757, 0.305, 480, 428],
    ['hotspot-movies', 0.7134, 0.28, 494, 335],
    ['hotspot-podcasts', 0.94, 0.54, 634, 191],
    ['hotspot-articles', 0.2, 0.7, 1039, 512],
    ['hotspot-videos', 0.733, 0.43, 479, 412],
    ['hotspot-recipes', 0.031, 0.17, 484, 352],
    ['hotspot-diary', 0.52, 0.65, 404, 177],
  ]

  let isDragging = false
  let startX = 0
  let currentX = 0
  let imageWidthPixels = 0
  let hasDragged = false
  const dragThreshold = 5
  let resizeTimer = null
  let keyPressed = false
  let keyDirection = 0

  function updateHotspots() {
    if (!imageWidthPixels) return

    const containerHeight = container.offsetHeight
    const containerWidth = container.offsetWidth
    const scaleFactor = containerHeight / ORIGINAL_IMAGE_HEIGHT

    hotspots.forEach((hotspotData) => {
      const [id, imgPosRatio, verticalRatio, origWidth, origHeight] = hotspotData
      const hotspotEl = document.getElementById(id)
      if (!hotspotEl) return

      if (origWidth && origHeight) {
        const scaledWidth = origWidth * scaleFactor
        const scaledHeight = origHeight * scaleFactor
        hotspotEl.style.width = `${scaledWidth}px`
        hotspotEl.style.height = `${scaledHeight}px`
      }

      const elementWidth = hotspotEl.offsetWidth || 0
      const hotspotPixelPosition = imgPosRatio * imageWidthPixels
      let screenPixelPosition = hotspotPixelPosition + currentX

      // Wrap horizontally across repeated panorama tiles
      screenPixelPosition =
        ((screenPixelPosition % imageWidthPixels) + imageWidthPixels) % imageWidthPixels
      if (screenPixelPosition > containerWidth) {
        screenPixelPosition -= imageWidthPixels
      }

      if (screenPixelPosition > -elementWidth && screenPixelPosition < containerWidth) {
        hotspotEl.style.display = 'flex'
        const verticalPosition = verticalRatio * containerHeight
        hotspotEl.style.transform = `translate(${screenPixelPosition}px, ${verticalPosition}px) translate(-50%, -50%)`
      } else {
        hotspotEl.style.display = 'none'
      }
    })
  }

  function recalculateDimensions() {
    const currentScaledHeight = container.offsetHeight
    imageWidthPixels = ORIGINAL_IMAGE_RATIO * currentScaledHeight

    if (imageWidthPixels <= 0) return

    render()
  }

  function render() {
    if (!imageWidthPixels) return

    if (currentX < -imageWidthPixels) {
      currentX += imageWidthPixels
    } else if (currentX > 0) {
      currentX -= imageWidthPixels
    }

    container.style.backgroundPositionX = `${currentX}px`
    updateHotspots()
  }

  const dragStart = (e) => {
    recalculateDimensions()
    isDragging = true
    hasDragged = false
    startX = e.clientX ?? (e.touches ? e.touches[0].clientX : 0)
    container.style.cursor = 'grabbing'
    requestAnimationFrame(drag)
  }

  const dragMove = (e) => {
    if (!isDragging) return
    e.preventDefault()

    const currentClientX = e.clientX ?? (e.touches ? e.touches[0].clientX : 0)
    const deltaX = currentClientX - startX

    if (Math.abs(deltaX) > dragThreshold) {
      hasDragged = true
    }

    currentX += deltaX
    startX = currentClientX
  }

  const dragEnd = () => {
    if (isDragging) {
      isDragging = false
      container.style.cursor = 'grab'
    }
  }

  function drag() {
    if (!isDragging) return
    render()
    requestAnimationFrame(drag)
  }

  function startScroll() {
    if (!keyPressed) return
    currentX += keyDirection * 10
    render()
    requestAnimationFrame(startScroll)
  }

  // Restore saved position if present, then always render
  const savedPosition = sessionStorage.getItem('panoramaPosition')
  if (savedPosition !== null) {
    const parsed = parseFloat(savedPosition)
    if (!Number.isNaN(parsed)) {
      currentX = parsed
    }
    sessionStorage.removeItem('panoramaPosition')
  }

  requestAnimationFrame(() => {
    recalculateDimensions()
  })

  const handleResize = () => {
    clearTimeout(resizeTimer)
    resizeTimer = setTimeout(recalculateDimensions, 200)
  }

  const handleKeyDown = (event) => {
    if (event.repeat) return
    if (event.key === 'ArrowLeft') {
      keyDirection = 1
      keyPressed = true
      startScroll()
    } else if (event.key === 'ArrowRight') {
      keyDirection = -1
      keyPressed = true
      startScroll()
    }
  }

  const handleKeyUp = (event) => {
    if (event.key === 'ArrowLeft' || event.key === 'ArrowRight') {
      keyPressed = false
      keyDirection = 0
    }
  }

  const handleTouchStart = (e) => {
    if (!e.target.closest('.hotspot')) {
      dragStart(e)
      e.preventDefault()
    }
  }

  const handleTouchMove = (e) => {
    if (isDragging) {
      dragMove(e)
      e.preventDefault()
    }
  }

  const handleTouchEnd = () => {
    if (isDragging) {
      dragEnd()
    }
  }

  window.addEventListener('resize', handleResize)
  container.addEventListener('mousedown', dragStart)
  document.addEventListener('mousemove', dragMove)
  document.addEventListener('mouseup', dragEnd)
  document.addEventListener('keydown', handleKeyDown)
  document.addEventListener('keyup', handleKeyUp)
  container.addEventListener('touchstart', handleTouchStart, { passive: false })
  document.addEventListener('touchmove', handleTouchMove, { passive: false })
  document.addEventListener('touchend', handleTouchEnd)

  const hotspotHandlers = []
  document.querySelectorAll('.hotspot').forEach((hotspot) => {
    const onClick = (e) => {
      if (hasDragged && e.screenX !== 0 && e.screenY !== 0) {
        e.preventDefault()
        e.stopPropagation()
      } else {
        sessionStorage.setItem('panoramaPosition', String(currentX))
      }
    }
    const onTouchEnd = (e) => {
      if (hasDragged) {
        e.preventDefault()
        e.stopPropagation()
      } else {
        sessionStorage.setItem('panoramaPosition', String(currentX))
      }
    }
    hotspot.addEventListener('click', onClick)
    hotspot.addEventListener('touchend', onTouchEnd)
    hotspotHandlers.push({ hotspot, onClick, onTouchEnd })
  })

  onBeforeUnmount(() => {
    clearTimeout(resizeTimer)
    window.removeEventListener('resize', handleResize)
    container.removeEventListener('mousedown', dragStart)
    document.removeEventListener('mousemove', dragMove)
    document.removeEventListener('mouseup', dragEnd)
    document.removeEventListener('keydown', handleKeyDown)
    document.removeEventListener('keyup', handleKeyUp)
    container.removeEventListener('touchstart', handleTouchStart)
    document.removeEventListener('touchmove', handleTouchMove)
    document.removeEventListener('touchend', handleTouchEnd)
    hotspotHandlers.forEach(({ hotspot, onClick, onTouchEnd }) => {
      hotspot.removeEventListener('click', onClick)
      hotspot.removeEventListener('touchend', onTouchEnd)
    })
  })
})
</script>

<template>
  <div id="panorama-container" :style="{ backgroundImage: `url(${panoramaBg})` }">
    <a href="/category/recipes" class="hotspot fixed-size-hotspot" id="hotspot-recipes">
      <img src="/src/assets/photos/room/recipes.png" alt="recipes" />
    </a>

    <a href="/logout" class="hotspot fixed-size-hotspot" id="hotspot-logout">
      <img src="/src/assets/photos/room/logout.png" alt="logout" />
    </a>

    <a href="/category/articles" class="hotspot fixed-size-hotspot" id="hotspot-articles">
      <img src="/src/assets/photos/room/articles.png" alt="notes for article category" />
    </a>

    <a href="/category/books" class="hotspot fixed-size-hotspot" id="hotspot-books">
      <img src="/src/assets/photos/room/books.png" alt="notes for book category" />
    </a>

    <a href="/category/music" class="hotspot fixed-size-hotspot" id="hotspot-music">
      <img src="/src/assets/photos/room/music.png" alt="notes for music" />
    </a>

    <a href="/category/diary" class="hotspot fixed-size-hotspot" id="hotspot-diary">
      <img src="/src/assets/photos/room/diary.png" alt="diary" />
    </a>

    <a href="/category/movies" class="hotspot fixed-size-hotspot" id="hotspot-movies">
      <img src="/src/assets/photos/room/films.png" alt="notes for movies" />
    </a>

    <a href="/category/series" class="hotspot fixed-size-hotspot" id="hotspot-series">
      <img src="/src/assets/photos/room/shows.png" alt="notes for shows" />
    </a>

    <a href="/category/videos" class="hotspot fixed-size-hotspot" id="hotspot-videos">
      <img src="/src/assets/photos/room/videos.png" alt="notes for videos" />
    </a>

    <a href="/category/podcasts" class="hotspot fixed-size-hotspot" id="hotspot-podcasts">
      <img src="/src/assets/photos/room/podcasts.png" alt="notes for podcasts" />
    </a>
  </div>
</template>

<style scoped>
#panorama-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden; /* hides scrollbar */
  position: relative;
  z-index: 1;

  /* background-image: url('src/assets/photos/room/blue_jpeg.jpg');  set the single image as a background */
  background-repeat: repeat-x; /* allows the image to seamlessly loop */
  background-size: auto 100vh; /* scale the image height to fit the viewport */
  background-position-x: 0; /* Position controlled by JS */

  cursor: grab;
}

/* ------------ hotspots --------- */
.hotspot {
  position: absolute;
  z-index: 5;
  transition: none;
  will-change: transform;
  color: white;
  cursor: pointer;
  padding: 0;
  text-decoration: none;
  display: flex;
  align-items: center;
  justify-content: center;
  -webkit-tap-highlight-color: transparent; /* Remove tap highlight on mobile */
}

.fixed-size-hotspot {
  border: none;
}

.fixed-size-hotspot img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  pointer-events: auto; /* Allow clicks/touches */
}

.hotspot:hover,
.hotspot:focus-visible {
  filter: grayscale(100%) sepia(100%) hue-rotate(270deg) saturate(3);
  /*transition: filter 0.2s ease;*/
}
</style>
