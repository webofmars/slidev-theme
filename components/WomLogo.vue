<script setup>
import { computed } from 'vue'
import logoColorUrl from '../assets/logo-color.png'
import logoWhiteUrl from '../assets/logo-white.png'
import logoBlackUrl from '../assets/logo-black.png'

// PNG source dimensions: 265 × 160 px  →  aspect ≈ 1.65625
const PNG_W = 265
const PNG_H = 160

const props = defineProps({
  variant: {
    type: String,
    default: 'color',
    validator: (v) => ['color', 'white', 'black'].includes(v),
  },
  height: {
    type: [Number, String],
    default: 36,
  },
})

const src = computed(() => {
  if (props.variant === 'white') return logoWhiteUrl
  if (props.variant === 'black') return logoBlackUrl
  return logoColorUrl
})

const h = computed(() =>
  typeof props.height === 'number' ? props.height : parseInt(props.height)
)

const w = computed(() => Math.round(h.value * PNG_W / PNG_H))
</script>

<template>
  <img
    :src="src"
    :width="w"
    :height="h"
    class="wom-logo"
    alt="webofmars"
    draggable="false"
  />
</template>

<style scoped>
.wom-logo {
  display: inline-block;
  flex-shrink: 0;
  object-fit: contain;
  vertical-align: middle;
  box-shadow: none !important;
  border: none !important;
  background: transparent !important;
}
</style>
