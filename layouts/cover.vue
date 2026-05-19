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

    <!-- Logo top-right -->
    <div class="cover-logo">
      <WomLogo variant="white" height="40" />
    </div>

    <!-- Main content slot -->
    <div class="cover-content">
      <slot />
    </div>

    <!-- Bottom bar -->
    <div class="cover-footer">
      <span class="cover-footer-brand">webofmars.com</span>
      <span class="cover-footer-separator">·</span>
      <span>Formation DevOps</span>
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

/* Decorative accent bar at top */
.cover-bg::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background: linear-gradient(90deg, #09d4fd, #ff5a02);
}

.cover-logo {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  z-index: 10;
}

.cover-content {
  position: relative;
  z-index: 5;
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 3rem 4rem;
  color: #ffffff;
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

.cover-footer {
  position: relative;
  z-index: 5;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1.5rem;
  background: rgba(0 0 0 / 20%);
  color: rgba(255 255 255 / 60%);
  font-size: 0.78rem;
  letter-spacing: 0.03em;
}

.cover-footer-brand {
  color: #09d4fd;
  font-weight: 600;
}

.cover-footer-separator {
  opacity: 0.4;
}
</style>
