<script setup lang="ts">
const features = [
  {
    title: "Every agent gets its own environment",
    description:
      "Run agents in parallel without stepping on each other or on production.",
  },
  {
    title: "Preview every PR",
    description:
      "Every pull request gets its own preview. No surprises after merge.",
  },
  {
    title: "Undo mistakes in seconds",
    description:
      "Rollback to any previous version instantly when something breaks.",
  },
];
</script>

<template>
  <section>
    <div class="mx-auto max-w-[1160px]">
      <div class="grid grid-cols-12 gap-x-4">
        <!-- 左側的線 -->
        <div class="col-start-1 col-span-1">
          <div :class="['mx-auto', 'w-[6px]', 'h-full', 'bg-success/20']"></div>
        </div>

        <div class="col-start-2 col-span-6 px-6 py-20">
          <div class="max-w-[544px] flex flex-col items-start">
            <div
              class="px-3 py-1.5 bg-success/10 rounded-xl text-sm text-white tracking-[0.3px]"
            >
              Evolve and collaborate
            </div>

            <div class="pt-12">
              <h2
                class="text-white text-[36px] leading-[48px] tracking-[-1.8px] font-light"
              >
                Unbroken loops
                <br />
                from idea to production
              </h2>

              <p class="pt-3 text-white/65 text-[18px] leading-[1.6]">
                Spin up an isolated environment for every PR or agent task, with
                your services and config cloned from production. Preview every
                change, and roll back any deploy in one click.
              </p>

              <div class="pt-1">
                <a href="#" class="text-white text-[18px] font-light">
                  Learn more →
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="h-[825px] bg-gray-800"></div>

      <div class="grid grid-cols-12 gap-x-4">
        <!-- 左側的線 -->
        <div class="col-start-1 col-span-1">
          <div :class="['mx-auto', 'w-[6px]', 'h-full', 'bg-success/20']"></div>
        </div>

        <div class="col-start-2 col-span-11 pt-32 pb-32 px-14 shrink-1">
          <div class="flex gap-8 pb-16 border-b-[1px] border-white/20">
            <div v-for="item in features" :key="item.title">
              <!-- icon -->
              <div class="w-[20px] h-[20px] bg-white"></div>
              <div class="pt-4 flex flex-col gap-1">
                <p class="text-white">{{ item.title }}</p>
                <p class="text-white/50">
                  {{ item.description }}
                </p>
              </div>
            </div>
          </div>

          <div class="pt-8 text-white flex flex-row gap-4 items-center">
            <div class="w-[20px] h-[20px] bg-white"></div>

            <div class="text-white">Alternative to</div>

            <div class="w-[24px] h-[24px] bg-white"></div>
            <div class="w-[24px] h-[24px] bg-white"></div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
