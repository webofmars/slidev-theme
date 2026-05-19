<script setup>
defineProps({
  label: String,
})
</script>

<template>
  <div class="wom-chapter slidev-layout">
    <div class="chapter-bg" />
    <!-- Vertical gradient bar on left -->
    <div class="chapter-accent-bar" />
    <div class="chapter-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.wom-chapter {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  height: 100%;
  overflow: hidden;
  padding-bottom: 35px;
  padding-left: 5.5rem;
  padding-right: 3rem;
}

/* Same dark gradient background as cover */
.chapter-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #2c285b 0%, #1a1740 60%, #0a0820 100%);
  z-index: 0;
}

/* Subtle cyan glow on the right for depth */
.chapter-bg::after {
  content: '';
  position: absolute;
  top: 50%;
  right: -80px;
  transform: translateY(-50%);
  width: 480px;
  height: 480px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(9, 212, 253, 0.07) 0%, rgba(9, 212, 253, 0) 70%);
}

/* Vertical 3-color accent bar — the chapter marker */
.chapter-accent-bar {
  position: absolute;
  top: 0;
  left: 0;
  width: 10px;
  height: 100%;
  background: linear-gradient(180deg, #2c285b 0%, #09d4fd 50%, #ec10d7 100%);
  z-index: 5;
}

.chapter-content {
  position: relative;
  z-index: 5;
  max-width: 82%;
}

/* Large white chapter title */
.chapter-content :deep(h1) {
  font-size: 4rem;
  color: #ffffff;
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 1rem;
  text-shadow: 0 2px 16px rgb(0 0 0 / 30%);
}

/* Subtitle h2 in cyan */
.chapter-content :deep(h2) {
  font-size: 1.5rem;
  color: #09d4fd;
  font-weight: 400;
  margin-top: 0;
  margin-bottom: 0;
}

/* Paragraph in muted white */
.chapter-content :deep(p) {
  font-size: 1.2rem;
  color: rgba(255, 255, 255, 0.65);
  font-weight: 400;
  margin-top: 0.5rem;
}
</style>
