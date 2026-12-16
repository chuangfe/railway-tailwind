<script setup lang="ts">
import SectionStack, { type SectionStackThemes } from "./SectionStack.vue";

const data = {
  theme: "build" as SectionStackThemes,
  badgeText: "Build and deploy",
  titleLines: ["Your whole product", "in one place"],
  description:
    "Services, databases, workers, and cron jobs on one canvas. Connect a repo or point your agent at it, and Railway handles config, builds, and previews.",
  learnMoreText: "Learn more →",
  learnMoreHref: "#",
  features: [
    {
      title: "See your infrastructure",
      description:
        "Craft on a visual canvas that makes your entire stack visible at a glance.",
    },
    {
      title: "Correct config. All the time",
      description:
        "Railway reads your code and sets the right settings, automatically.",
    },
    {
      title: "Edit anything in context",
      description: "Modify settings directly from the canvas. YAML optional.",
    },
  ],
  alternativeLabel: "Alternative to",
};
</script>

<template>
  <SectionStack v-bind="data" />
</template>
