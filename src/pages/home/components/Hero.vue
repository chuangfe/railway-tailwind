<script setup lang="ts">
import BG from "@/assets/bg-train-dusk.webp";

import nous from "@/assets/icon-company-nous-logo-white.svg";
import clay from "@/assets/icon-company-clay-logo-white.svg";
import blackforestlabs from "@/assets/icon-company-blackforestlabs-logo-white.svg";
import memo0 from "@/assets/icon-company-mem0-logo-white.svg";
import browseruse from "@/assets/icon-company-browseruse-logo-white.svg";
import polymarket from "@/assets/icon-company-polymarket-logo-white.svg";
import togetherai from "@/assets/icon-company-togetherai-logo-white.svg";
import higgsfield from "@/assets/icon-company-higgsfield-logo-white.svg";
import comcast from "@/assets/icon-company-comcast-logo-white.svg";
import redbull from "@/assets/icon-company-redbull-logo-white.svg";
import twilio from "@/assets/icon-company-twilio-logo-white.svg";
import corsair from "@/assets/icon-company-corsair-logo-white.svg";
</script>

<template>
  <section class="container">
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

      <!-- svg 動畫站位 -->
      <div class="relative w-full h-[800px]">
        <div class="max-w-[1062px] h-[756px] mx-auto bg-gray-800"></div>
      </div>

      <!-- 相關公司 -->
      <div
        class="relative mt-1 grid grid-cols-6 grid-rows-2 border-1 border-white/20"
      >
        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="nous" alt="nous" class="max-w-[36px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="clay" alt="clay" class="max-w-[86px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="blackforestlabs" alt="blackforestlabs" class="max-w-[106px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="memo0" alt="memo0" class="max-w-[90px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="browseruse" alt="browseruse" class="max-w-[116px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="polymarket" alt="polymarket" class="max-w-[112px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="togetherai" alt="togetherai" class="max-w-[104px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="higgsfield" alt="higgsfield" class="max-w-[106px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="comcast" alt="comcast" class="max-w-[94px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="redbull" alt="redbull" class="max-w-[120px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="twilio" alt="twilio" class="max-w-[80px]" />
        </div>

        <div
          class="w-full h-[105px] flex justify-center items-center border-1 border-white/20"
        >
          <img :src="corsair" alt="corsair" class="max-w-[98px]" />
        </div>
      </div>
    </div>
  </section>
</template>
