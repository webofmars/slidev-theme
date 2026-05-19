<script setup>
defineProps({
  // URL de l'image (optionnel — sinon utiliser <WomPlaceholder> dans le slot image)
  image: {
    type: String,
    default: '',
  },
  imageAlt: {
    type: String,
    default: '',
  },
})
</script>

<template>
  <div class="wom-illustration-right slidev-layout">
    <!-- Header accent bar -->
    <div class="layout-topbar" />

    <!-- Logo -->
    <div class="layout-logo">
      <WomLogo variant="color" height="28" />
    </div>

    <!-- Two-column body -->
    <div class="layout-body">
      <!-- Left: text content -->
      <div class="layout-col-text">
        <slot />
      </div>

      <!-- Right: image / illustration slot -->
      <div class="layout-col-image">
        <img v-if="image" :src="image" :alt="imageAlt" class="layout-image" />
        <slot v-else name="image" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.wom-illustration-right {
  position: relative;
  display: flex;
  flex-direction: column;
  height: 100%;
  padding: 0;
  overflow: hidden;
}

.layout-topbar {
  height: 4px;
  background: linear-gradient(90deg, #09d4fd, #ff5a02);
  flex-shrink: 0;
}

.layout-logo {
  position: absolute;
  top: 1rem;
  right: 1rem;
  z-index: 10;
}

.layout-body {
  flex: 1;
  display: grid;
  grid-template-columns: 58fr 42fr;
  gap: 2rem;
  padding: 2rem 2.5rem 1.5rem;
  align-items: center;
}

.layout-col-text {
  overflow: auto;
}

.layout-col-text :deep(h1),
.layout-col-text :deep(h2) {
  margin-top: 0;
}

.layout-col-image {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
}

.layout-image {
  max-width: 100%;
  max-height: 70vh;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgb(0 0 0 / 15%);
  object-fit: contain;
}
</style>
