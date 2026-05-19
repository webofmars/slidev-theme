<script setup>
defineProps({
  title: {
    type: String,
    default: '',
  },
})
</script>

<template>
  <div class="wom-default slidev-layout">
    <!-- Top accent bar -->
    <div class="layout-topbar" />

    <!-- Logo -->
    <div class="layout-logo">
      <WomLogo variant="color" height="28" />
    </div>

    <!-- Content area -->
    <div class="layout-content">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.wom-default {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
}

.layout-topbar {
  height: 4px;
  background: linear-gradient(90deg, #09d4fd, #ff5a02);
  flex-shrink: 0;
}

.layout-logo {
  position: absolute;
  top: 0.75rem;
  right: 1rem;
  z-index: 10;
}

.layout-content {
  flex: 1;
  padding: 2rem 2.5rem 1.5rem;
  overflow: auto;
}

.layout-content :deep(h1),
.layout-content :deep(h2) {
  margin-top: 0;
}
</style>
