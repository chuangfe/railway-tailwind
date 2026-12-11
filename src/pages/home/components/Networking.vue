<script setup lang="ts"></script>

<template>
  <section class="border-b border-white/10">
    <div class="container">
      <div class="mx-auto max-w-[1160px] grid grid-cols-12 gap-x-4">
        <div class="col-start-1 col-span-1 text-white">
          <div class="mx-auto w-[6px] h-full bg-success/20"></div>
        </div>

        <div
          class="col-start-2 col-span-6 px-6 py-24 flex flex-col items-start"
        >
          <div class="px-3 py-1.5 text-success bg-success/10 rounded-lg">
            Network and connect
          </div>

          <div class="pt-8">
            <h2 class="text-white text-[36px] font-extralight tracking-[2.5px]">
              Instant networking.
              <br />
              Zero setup.
            </h2>

            <p class="pt-3 text-white/[0.65] text-[18px]">
              Private networking, public endpoints, SSL, load balancing, and
              DDoS protection are live from the moment you deploy, so neither
              you nor your agents have to wire them up.
            </p>

            <p class="text-white text-[18px] pt-1">
              <a href="#">Learn more →</a>
            </p>
          </div>

          <div class="pt-12 flex flex-col gap-6">
            <div class="flex flex-col gap-12">
              <div class="flex flex-row gap-4 items-center">
                <div class="w-[20px] h-[20px] bg-success shrink-0"></div>

                <div class="flex flex-col gap-1">
                  <div class="text-white font-extralight">
                    Private, fast connections by default
                  </div>

                  <div class="text-white/50">
                    100 Gbps internal networking without VPC configuration.
                  </div>
                </div>
              </div>

              <div class="flex flex-row gap-4 items-center">
                <div class="w-[20px] h-[20px] bg-success shrink-0"></div>

                <div class="flex flex-col gap-1">
                  <div class="text-white font-extralight">
                    Protocol detection built-in
                  </div>

                  <div class="text-white/50">
                    HTTP, TCP, gRPC, WebSockets handled automatically.
                  </div>
                </div>
              </div>

              <div class="flex flex-row gap-4 items-center">
                <div class="w-[20px] h-[20px] bg-success shrink-0"></div>

                <div class="flex flex-col gap-1">
                  <div class="text-white font-extralight">
                    Protected at our own edge
                  </div>

                  <div class="text-white/50">
                    Traffic runs through our bare-metal edge network with DDoS
                    protection built in, plus one-click Under Attack mode when
                    you need it.
                  </div>
                </div>
              </div>
            </div>

            <div class="flex flex-row gap-4 items-center">
              <div class="w-[20px] h-[20px] bg-success"></div>

              <div class="text-white">Alternative to</div>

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
