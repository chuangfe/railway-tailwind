<script setup lang="ts">
import BG from "@/assets/bg-train-dusk.webp";

</script>

<template>
  <section class="container mx-auto px-4 pb-4">
    <div class="relative">
      <!-- 背景圖 -->
      <img
        :src="BG"
        alt="bg-train"
        class="w-full h-full object-cover absolute inset-0 border border-white/40 rounded-[8px]"
      />
      <div class="absolute inset-0 rounded-[8px] bg-black/50"></div>

      <!-- 標題 -->
      <div class="relative flex flex-col pt-32 pb-12 px-4">
        <h1
          class="text-white text-[54px] text-center font-medium leading-[1.12] tracking-[0.8px]"
        >
          Let agents ship products
          <br />
          as fast as they write code
        </h1>

        <p
          class="text-white/80 text-[18px] text-center leading-7 pt-6 tracking-[1.2px]"
        >
          Build, test, deploy, and improve your entire product in one loop, with
          your
          <a class="underline hover:text-white transition-colors" href="#"
            >agents</a
          >
          .
        </p>

        <div class="mx-auto pt-8 flex gap-3">
          <button
            class="px-6 py-3 rounded-[8px] border border-white/40 bg-accent"
          >
            <span class="text-white text-[20px] font-medium">Deploy →</span>
          </button>

          <button
            class="px-6 py-3 rounded-[8px] border border-white/40 bg-oatmeal/80"
          >
            <span class="text-white text-[20px] font-medium">Agents</span>
          </button>
        </div>
      </div>

      <!-- 動畫容器 -->
      <div class="relative w-full h-[800px]"></div>
    </div>
  </section>
</template>
