<script setup lang="ts">
export type SectionRailThemes = "success" | "tangerine";

interface Feature {
  title: string;
  description: string;
}

const {
  theme = "success",
  badgeText = "Network and connect",
  titleLines = ["Instant networking.", "Zero setup."],
  description = "Private networking, public endpoints, SSL, load balancing, and DDoS protection are live from the moment you deploy, so neither you nor your agents have to wire them up.",
  learnMoreText = "Learn more →",
  learnMoreHref = "#",
  features = [
    {
      title: "Private, fast connections by default",
      description: "100 Gbps internal networking without VPC configuration.",
    },
    {
      title: "Protocol detection built-in",
      description: "HTTP, TCP, gRPC, WebSockets handled automatically.",
    },
    {
      title: "Protected at our own edge",
      description:
        "Traffic runs through our bare-metal edge network with DDoS protection built in, plus one-click Under Attack mode when you need it.",
    },
  ],
  alternativeLabel = "Alternative to",
} = defineProps<{
  theme?: SectionRailThemes;
  badgeText?: string;
  titleLines?: string[];
  description?: string;
  learnMoreText?: string;
  learnMoreHref?: string;
  features?: Feature[];
  alternativeLabel?: string;
}>();

const themeClassMap = {
  success: {
    bg20: "bg-success/20",
    bg10: "bg-success/10",
    bg: "bg-success",
    text: "text-success",
  },
  tangerine: {
    bg20: "bg-tangerine/20",
    bg10: "bg-tangerine/10",
    bg: "bg-tangerine",
    text: "text-tangerine",
  },
};
</script>

<template>
  <section class="border-b border-white/10">
    <div class="container">
      <div class="mx-auto max-w-[1160px] grid grid-cols-12 gap-x-4">
        <!-- 左側的線 -->
        <div class="col-start-1 col-span-1">
          <div
            :class="['mx-auto', 'w-[6px]', 'h-full', themeClassMap[theme].bg20]"
          ></div>
        </div>

        <div
          class="col-start-2 col-span-6 px-6 py-24 flex flex-col items-start"
        >
          <div
            v-if="badgeText"
            :class="[
              'px-3',
              'py-1.5',
              themeClassMap[theme].text,
              themeClassMap[theme].bg10,
              'rounded-lg',
            ]"
          >
            {{ badgeText }}
          </div>

          <div class="pt-8">
            <h2 class="text-white text-[36px] font-extralight tracking-[2.5px]">
              <template v-for="(line, index) in titleLines" :key="line">
                <br v-if="index > 0" />
                {{ line }}
              </template>
            </h2>

            <p class="pt-3 text-white/[0.65] text-[18px]">
              {{ description }}
            </p>

            <p class="text-white text-[18px] pt-1">
              <a :href="learnMoreHref">{{ learnMoreText }}</a>
            </p>
          </div>

          <div class="pt-12 flex flex-col gap-6">
            <div v-if="features.length" class="flex flex-col gap-12">
              <div
                v-for="feature in features"
                :key="feature.title"
                class="flex flex-row gap-4 items-center"
              >
                <div
                  :class="[
                    'w-[20px]',
                    'h-[20px]',
                    themeClassMap[theme].bg,
                    'shrink-0',
                  ]"
                ></div>

                <div class="flex flex-col gap-1">
                  <div class="text-white font-extralight">
                    {{ feature.title }}
                  </div>

                  <div class="text-white/50">
                    {{ feature.description }}
                  </div>
                </div>
              </div>
            </div>

            <div class="flex flex-row gap-4 items-center">
              <div
                :class="['w-[20px]', 'h-[20px]', themeClassMap[theme].bg]"
              ></div>

              <div class="text-white">{{ alternativeLabel }}</div>

              <div class="w-[24px] h-[24px] bg-white"></div>
              <div class="w-[24px] h-[24px] bg-white"></div>
              <div class="w-[24px] h-[24px] bg-white"></div>
              <div class="w-[24px] h-[24px] bg-white"></div>
              <div class="w-[24px] h-[24px] bg-white"></div>
            </div>
          </div>
        </div>

        <!-- svg 動畫站位 -->
        <div class="col-start-8 col-span-5 py-32">
          <div class="h-[508px] bg-gray-800"></div>
        </div>
      </div>
    </div>
  </section>
</template>
