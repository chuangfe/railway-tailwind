<script setup lang="ts">
import Header from "./components/Header.vue";
import Hero from "./components/Hero.vue";
</script>

<template>
  <div class="min-h-screen bg-oatmeal">
    <Header />

    <main class="flex flex-col gap-4 px-4 pb-4">
      <Hero />
    </main>
  </div>
</template>
