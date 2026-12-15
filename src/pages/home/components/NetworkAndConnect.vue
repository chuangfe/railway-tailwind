<script setup lang="ts">
import SectionRail, { type SectionRailThemes } from './SectionRail.vue';

const data = {
  theme: "success" as SectionRailThemes,
  badgeText: "Network and connect",
  titleLines: ["Instant networking.", "Zero setup."],
  description:
    "Private networking, public endpoints, SSL, load balancing, and DDoS protection are live from the moment you deploy, so neither you nor your agents have to wire them up.",
  learnMoreText: "Learn more →",
  learnMoreHref: "#",
  features: [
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
  alternativeLabel: "Alternative to",
};
</script>

<template>
  <SectionRail v-bind="data" />
</template>
