<script setup lang="ts">
import SectionRail, { type SectionRailThemes } from './SectionRail.vue';

const data = {
  theme: "tangerine" as SectionRailThemes,
  badgeText: "Scale and grow",
  titleLines: ["Grow big", "without the growing pains"],
  description:
    "Take a single instance to a global deployment without picking instance sizes. Pay only for the CPU and RAM your code actually uses, with hard spending limits so there are no surprise bills.",
  learnMoreText: "Learn more →",
  learnMoreHref: "#",
  features: [
    {
      title: "Handle more load and traffic",
      description: "Scale CPU and RAM or add replicas with load balancing.",
    },
    {
      title: "Reach users faster globally",
      description: "Run your application closer to where your users are.",
    },
    {
      title: "Pay for the work, not the box",
      description:
        "Usage-based pricing, metered by the minute. No idle headroom to pay for.",
    },
  ],
  alternativeLabel: "Alternative to",
};
</script>

<template>
  <SectionRail v-bind="data" />
</template>
