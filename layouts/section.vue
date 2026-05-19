<script setup>
defineProps({
  label: String,
})
</script>

<template>
  <div class="wom-section slidev-layout">
    <div class="section-bg" />

    <div class="section-logo">
      <WomLogo variant="white" height="32" />
    </div>

    <div class="section-content">
      <div class="section-badge" v-if="$slots.default">
        <slot />
      </div>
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
}

.section-bg {
  position: absolute;
  inset: 0;
  background: var(--wom-primary, #2c285b);
}

/* Decorative geometric accent */
.section-bg::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #09d4fd, #ff5a02);
}

.section-bg::after {
  content: '';
  position: absolute;
  bottom: -80px;
  right: -80px;
  width: 320px;
  height: 320px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(9, 212, 253, 0.12) 0%, rgba(9, 212, 253, 0) 70%);
}

.section-logo {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  z-index: 10;
}

.section-content {
  position: relative;
  z-index: 5;
  text-align: center;
  padding: 2rem;
  color: white;
  max-width: 80%;
}

/* h1 inside section slide */
.section-content :deep(h1),
.section-content :deep(p) {
  color: #09d4fd;
  font-size: 2.8rem;
  font-weight: 700;
  text-shadow: 0 2px 12px rgb(0 0 0 / 25%);
}

/* secondary text */
.section-content :deep(p) {
  font-size: 1.2rem;
  color: rgba(255 255 255 / 70%);
  font-weight: 400;
}

.section-badge {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
}
</style>
