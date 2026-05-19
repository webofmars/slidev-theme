<script setup>
defineProps({
  label: String,
})
</script>

<template>
  <div class="wom-section slidev-layout">
    <div class="section-bg" />
    <div class="section-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.wom-section {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  overflow: hidden;
  padding-bottom: 35px;
  text-align: center;
}

/* Background — same gradient as cover */
.section-bg {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #2c285b 0%, #1a1740 60%, #0a0820 100%);
  z-index: 0;
}

/* Pink glow bottom-left for visual variety vs chapter */
.section-bg::after {
  content: '';
  position: absolute;
  bottom: -60px;
  left: -60px;
  width: 420px;
  height: 420px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(236, 16, 215, 0.09) 0%, rgba(236, 16, 215, 0) 70%);
}

.section-content {
  position: relative;
  z-index: 5;
  max-width: 78%;
}

/* Section title — slightly smaller than chapter */
.section-content :deep(h1) {
  font-size: 3.8rem;
  color: #ffffff;
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 1rem;
  text-shadow: 0 2px 16px rgb(0 0 0 / 30%);
}

/* Subtitle h2 in cyan */
.section-content :deep(h2) {
  font-size: 1.4rem;
  color: #09d4fd;
  font-weight: 400;
  margin-top: 0;
  margin-bottom: 0;
}

/* Paragraph in muted white */
.section-content :deep(p) {
  font-size: 1.1rem;
  color: rgba(255, 255, 255, 0.65);
  font-weight: 400;
  margin-top: 0.5rem;
}
</style>
