<script setup lang="ts">
import SectionStack, { type SectionStackThemes } from "./SectionStack.vue";

const data = {
  theme: "monitor" as SectionStackThemes,
  badgeText: "Monitor and observe",
  titleLines: ["Logs, metrics, and traces.", "One query away."],
  description:
    "Write one RailQL query to chart metrics, search logs, or follow a request across services, then pin the result to a dashboard. Full visibility from the moment you deploy, for you and your agents.",
  learnMoreText: "Learn more →",
  learnMoreHref: "#",
  features: [
    {
      title: "Every signal in one place",
      description:
        "Metrics, logs, HTTP requests, and traces from every service, side by side.",
    },
    {
      title: "Alerts that reach you",
      description:
        "Slack, Discord, or emails the moment conditions you specify are met.",
    },
    {
      title: "Built for your agents",
      description: "Agents read the same logs, metrics, and traces you do, so they can debug issues and check fixes against real traffic.",
    },
  ],
  alternativeLabel: "Alternative to",
};
</script>

<template>
  <SectionStack v-bind="data" />
</template>
