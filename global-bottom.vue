<template>
  <div
    class="wom-footer-global"
    :class="{ 'wom-footer-dark': ['cover', 'section', 'chapter'].includes($nav.currentLayout) }"
  >
    <!-- Footer bar: logo | title | page number -->
    <div class="wom-footer-bar">
      <div class="wom-footer-logo">
        <WomLogo
          :variant="['cover', 'section', 'chapter'].includes($nav.currentLayout) ? 'white' : 'color'"
          :height="18"
        />
      </div>
      <div class="wom-footer-title">
        {{ $slidev.configs.title }}
      </div>
      <div class="wom-footer-page">
        {{ $nav.currentPage }}<span class="wom-footer-sep"> / </span>{{ $nav.total }}
      </div>
    </div>
    <!-- Progress bar -->
    <div class="wom-footer-progress-track">
      <div
        class="wom-footer-progress-bar"
        :style="{ width: ($nav.currentPage / $nav.total * 100) + '%' }"
      />
    </div>
  </div>
</template>

<style scoped>
.wom-footer-global {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  z-index: 100;
  pointer-events: none;
}

/* ─── Footer bar ─────────────────────────────────────────────────────────── */
.wom-footer-bar {
  display: flex;
  align-items: center;
  height: 32px;
  padding: 0 1rem;
  gap: 0.75rem;
  background: rgba(255, 255, 255, 0.95);
  border-top: 1px solid rgba(0, 0, 0, 0.08);
}

/* Dark variant (cover / section layouts) */
.wom-footer-dark .wom-footer-bar {
  background: rgba(0, 0, 0, 0.35);
  border-top-color: rgba(255, 255, 255, 0.12);
}

.wom-footer-logo {
  flex-shrink: 0;
  display: flex;
  align-items: center;
}

.wom-footer-title {
  flex: 1;
  text-align: center;
  font-size: 0.7rem;
  font-weight: 500;
  color: #506690;
  letter-spacing: 0.02em;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.wom-footer-dark .wom-footer-title {
  color: rgba(255, 255, 255, 0.6);
}

.wom-footer-page {
  font-size: 0.7rem;
  font-weight: 600;
  color: #2c285b;
  min-width: 3rem;
  text-align: right;
  flex-shrink: 0;
}

.wom-footer-dark .wom-footer-page {
  color: rgba(255, 255, 255, 0.8);
}

.wom-footer-sep {
  opacity: 0.4;
}

/* ─── Progress bar ───────────────────────────────────────────────────────── */
.wom-footer-progress-track {
  height: 3px;
  background: rgba(0, 0, 0, 0.08);
}

.wom-footer-dark .wom-footer-progress-track {
  background: rgba(255, 255, 255, 0.15);
}

.wom-footer-progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #2c285b, #09d4fd, #ec10d7);
  transition: width 0.25s ease;
}
</style>
