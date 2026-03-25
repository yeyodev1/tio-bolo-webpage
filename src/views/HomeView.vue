<script setup lang="ts">
import HeroSection from '@/components/HeroSection.vue';
import TheFooter from '@/components/TheFooter.vue';
</script>

<template>
  <div class="home-wrapper">
    <main class="home-view">
      <HeroSection />
      <!-- Otras secciones (Menú, Nosotros, etc.) irían aquí -->
    </main>
    <TheFooter />
  </div>
</template>

<style lang="scss" scoped>
.home-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.home-view {
  flex: 1;
}
</style>
