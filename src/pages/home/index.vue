<script setup lang="ts">
import Header from "./components/Header.vue";
import Hero from "./components/Hero.vue";
import BuildAndDeploy from "./components/BuildAndDeploy.vue";
import NetworkAndConnect from "./components/NetworkAndConnect.vue";
import ScaleAndGrow from "./components/ScaleAndGrow.vue";
import MonitorAndObserve from "./components/MonitorAndObserve.vue";
import EvolveAndCollaborate from "./components/EvolveAndCollaborate.vue";
</script>

<template>
  <div class="min-h-screen bg-oatmeal">
    <Header />

    <main class="flex flex-col px-4 pb-100">
      <div class="pb-4">
        <Hero />
      </div>

      <BuildAndDeploy />

      <NetworkAndConnect />

      <div class="border-b border-white/10"></div>

      <ScaleAndGrow />

      <MonitorAndObserve />

      <EvolveAndCollaborate />
    </main>
  </div>
</template>
