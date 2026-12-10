<script setup lang="ts">
import Logo from "@/assets/logo.vue";
import NavArrow from "@/assets/nav-arrow.vue";
</script>

<template>
  <div class="sticky top-0 z-1 bg-oatmeal">
    <div
      class="max-w-[1160px] mx-auto py-4 text-white flex justify-between items-center"
    >
      <div class="shrink-0 h-[22px] w-[101.375px] md:h-6 md:w-[110.591px]">
        <Logo />
      </div>

      <nav class="shrink-0 text-sm text-gray-300">
        <ul class="flex gap-2">
          <li class="group">
            <button class="px-3 h-10 flex items-center gap-2">
              <span>Product</span>
              <NavArrow />
            </button>
          </li>

          <li class="group">
            <button class="px-3 h-10 flex items-center gap-2">
              <span>Developers</span>
              <NavArrow />
            </button>
          </li>

          <li class="group">
            <button class="px-3 h-10 flex items-center gap-2">
              <span>Enterprise</span>
              <NavArrow />
            </button>
          </li>

          <li class="group">
            <button class="px-3 h-10 flex items-center gap-2">
              <span>Company</span>
              <NavArrow />
            </button>
          </li>

          <li class="group">
            <button class="px-3 h-10 flex items-center gap-2">
              <span>Pricing</span>
            </button>
          </li>
        </ul>
      </nav>

      <div class="shrink-0 flex gap-3 text-sm text-gray-300">
        <button class="h-10 px-3">Sign in</button>
        <button class="h-10 px-3">Book a demo</button>
      </div>
    </div>
  </div>
</template>
