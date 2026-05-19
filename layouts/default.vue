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

.layout-content {
  flex: 1;
  padding: 2rem 2.5rem 2.75rem;
  overflow: hidden;
}

.layout-content :deep(h1),
.layout-content :deep(h2) {
  margin-top: 0;
}
</style>
