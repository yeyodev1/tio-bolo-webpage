<script setup lang="ts">
import logoUrl from '@/assets/logo/image.png';
</script>

<template>
  <section class="hero-section">
    <div class="hero-content">
      <img :src="logoUrl" alt="Logo de La Cocina del Tío Bolo" class="hero-logo" />
      <h1 class="hero-title">La Cocina del Tío Bolo</h1>
      <p class="hero-subtitle">Desayunos | Almuerzos | Platos Típicos a la Carta</p>
      <a href="#menu" class="hero-cta">Ver nuestro menú</a>
    </div>
  </section>
</template>

<style lang="scss" scoped>
.hero-section {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 80vh;
  background-color: $primary-dark;
  color: $white;
  text-align: center;
  padding: 2rem;
}

.hero-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  max-width: 800px;
}

.hero-logo {
  width: 180px;
  height: auto;
  border-radius: 50%;
  border: 4px solid $alert-warning;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  margin-bottom: 1rem;
}

.hero-title {
  font-family: $font-principal;
  font-size: clamp(2rem, 5vw, 4rem);
  font-weight: 800;
  margin: 0;
  line-height: 1.2;
}

.hero-subtitle {
  font-family: $font-secondary;
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  color: $text-secondary;
  margin: 0;
  max-width: 600px;
}

.hero-cta {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.875rem 2rem;
  background-color: $primary;
  color: $white;
  font-family: $font-principal;
  font-weight: 600;
  text-decoration: none;
  border-radius: 8px;
  transition: filter 0.3s ease, transform 0.2s ease;

  &:hover {
    filter: brightness(0.9);
    transform: translateY(-2px);
  }
}

@media (max-width: 768px) {
  .hero-section {
    min-height: 60vh;
  }
  
  .hero-logo {
    width: 140px;
  }
}
</style>
