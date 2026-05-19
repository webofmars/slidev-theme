<script setup>
import { computed } from 'vue'

/**
 * WomPlaceholder — Réservation visuelle pour une illustration à venir
 *
 * Utilisation :
 *   <WomPlaceholder width="600" height="350" label="Schéma : pipeline CI/CD" />
 *
 * Props:
 *   width  : largeur en px (number | string)
 *   height : hauteur en px (number | string)
 *   label  : description de l'illustration attendue
 */
const props = defineProps({
  width: {
    type: [Number, String],
    default: 600,
  },
  height: {
    type: [Number, String],
    default: 350,
  },
  label: {
    type: String,
    default: 'Illustration à ajouter',
  },
})

const src = computed(
  () => `https://picsum.photos/${props.width}/${props.height}?grayscale&blur=2`
)

const containerStyle = computed(() => ({
  width: typeof props.width === 'number' ? `${props.width}px` : props.width,
  maxWidth: '100%',
}))
</script>

<template>
  <figure class="wom-placeholder" :style="containerStyle">
    <img :src="src" :width="width" :height="height" :alt="label" class="wom-placeholder-img" />
    <figcaption class="wom-placeholder-label">
      <span class="wom-placeholder-icon">🖼</span>
      {{ label }}
    </figcaption>
  </figure>
</template>

<style scoped>
.wom-placeholder {
  position: relative;
  display: inline-flex;
  flex-direction: column;
  gap: 0;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgb(0 0 0 / 20%);
  margin: 0;
}

.wom-placeholder-img {
  display: block;
  width: 100%;
  height: auto;
  object-fit: cover;
  border-radius: 0;
  box-shadow: none;
  filter: grayscale(0.3);
}

.wom-placeholder-label {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: rgba(44 40 91 / 80%);
  color: rgba(255 255 255 / 90%);
  font-size: 0.72rem;
  font-family: 'Fira Code', monospace;
  padding: 0.4rem 0.6rem;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  letter-spacing: 0.02em;
  backdrop-filter: blur(4px);
}

.wom-placeholder-icon {
  font-size: 0.9rem;
}
</style>
