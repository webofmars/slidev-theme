<script setup>
defineProps({
  title: String,
  info: String,
})
</script>

<template>
  <div class="wom-cover slidev-layout">
    <!-- Gradient background -->
    <div class="cover-bg" />

    <!-- Gradient frame border running all the way around -->
    <div class="cover-frame" />

    <!-- Main content slot -->
    <div class="cover-content">
      <slot />
    </div>

  </div>
</template>

<style scoped>
.wom-cover {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
}

.cover-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #2c285b 0%, #1a1740 60%, #0a0820 100%);
  z-index: 0;
}

/* Gradient frame - conic-gradient flows around all 4 edges */
.cover-frame {
  position: absolute;
  inset: 0;
  z-index: 6;
  pointer-events: none;
  padding: 10px;
  background: conic-gradient(
    from 315deg,
    #2c285b   0%,
    #09d4fd  25%,
    #ec10d7  50%,
    #09d4fd  75%,
    #2c285b 100%
  );
  /* Mask: show only the padding (border) area, hide the inner content area */
  -webkit-mask:
    linear-gradient(#000, #000) content-box,
    linear-gradient(#000, #000);
  -webkit-mask-composite: xor;
  mask:
    linear-gradient(#000, #000) content-box,
    linear-gradient(#000, #000);
  mask-composite: exclude;
}


.cover-content {
  position: relative;
  z-index: 5;
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3rem 4rem;
  color: #ffffff;
  text-align: center;
}

/* Override typography for cover dark background */
.cover-content :deep(h1) {
  font-size: 3.2rem;
  color: #ffffff;
  text-shadow: 0 2px 8px rgb(0 0 0 / 30%);
  line-height: 1.1;
  margin-bottom: 1rem;
}

.cover-content :deep(h2) {
  font-size: 1.6rem;
  color: #09d4fd;
  font-weight: 500;
}

.cover-content :deep(p) {
  color: rgba(255 255 255 / 80%);
  font-size: 1rem;
}

</style>
