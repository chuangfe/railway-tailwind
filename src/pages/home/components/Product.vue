<script setup lang="ts"></script>

<template>
  <section class="container">
    <div
      class="border border-white/40 rounded-[8px] bg-product-bg min-h-[1000px]"
    >
      <div class="mx-auto max-w-[1160px]">
        <div class="flex flex-row">
          <div class="w-[68px] relative shrink-0 flex flex-row justify-center">
            <div class="w-[6px] h-full bg-white/10"></div>
          </div>

          <div class="pt-32 pb-20 px-14 shrink-1">
            <div class="max-w-[544px] flex flex-col items-start">
              <div
                class="px-3 py-1.5 text-white text-sm bg-white/[0.08] rounded-lg"
              >
                Build and deploy
              </div>

              <div
                class="pt-8 font-extralight text-[36px] leading-[48px] tracking-[1.8px] text-white"
              >
                <h2>
                  Your whole product
                  <br />
                  in one place
                </h2>
              </div>

              <p
                class="pt-3 text-[18px] leading-[1.6] font-light tracking-[0.4px] text-white/[0.65]"
              >
                Services, databases, workers, and cron jobs on one canvas.
                Connect a repo or point your agent at it, and Railway handles
                config, builds, and previews.
                <a href="#" class="font-light text-white">Learn more →</a>
              </p>
            </div>
          </div>
        </div>

        <!-- svg 動畫佔位 -->
        <div class="h-[825px]"></div>

        <div class="flex flex-row">
          <div class="w-[68px] relative shrink-0 flex flex-row justify-center">
            <div class="w-[6px] h-full bg-white/10"></div>
          </div>

          <div class="pt-32 pb-32 px-14 shrink-1">
            <div class="flex gap-8 pb-16 border-b-[1px] border-white/20">
              <div>
                <!-- icon -->
                <div class="w-[20px] h-[20px] bg-white"></div>
                <div class="pt-4 flex flex-col gap-1">
                  <p class="text-white">See your infrastructure</p>
                  <p class="text-white/50">Craft on a visual canvas that makes your entire stack visible at a glance.</p>
                </div>
              </div>

              <div>
                <!-- icon -->
                <div class="w-[20px] h-[20px] bg-white"></div>
                <div class="pt-4 flex flex-col gap-1">
                  <p class="text-white">Correct config. All the time</p>
                  <p class="text-white/50">Railway reads your code and sets the right settings, automatically.</p>
                </div>
              </div>

              <div>
                <!-- icon -->
                <div class="w-[20px] h-[20px] bg-white"></div>
                <div class="pt-4 flex flex-col gap-1">
                  <p class="text-white">Edit anything in context</p>
                  <p class="text-white/50">Modify settings directly from the canvas. YAML optional.</p>
                </div>
              </div>
            </div>

            <div class="pt-8 text-white flex flex-row gap-4 items-center">
                <div class="w-[20px] h-[20px] bg-white"></div>

                <div class="text-white">Alternative to</div>

                <div class="w-[24px] h-[24px] bg-white"></div>
                <div class="w-[24px] h-[24px] bg-white"></div>
                <div class="w-[24px] h-[24px] bg-white"></div>
                <div class="w-[24px] h-[24px] bg-white"></div>
                <div class="w-[24px] h-[24px] bg-white"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
