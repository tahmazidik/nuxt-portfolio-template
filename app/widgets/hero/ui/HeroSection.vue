<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'
</script>

<template>
  <header class="border-b border-black/5 bg-[#f8f2e8]/80 backdrop-blur">
    <Container>
      <div class="flex items-center justify-between py-4">
        <div class="flex items-center gap-3">
          <div class="flex h-10 w-10 items-center justify-center rounded-full border border-black/15 text-xs font-semibold">
            VA
          </div>
          <div class="space-y-1">
            <span class="block text-[11px] font-semibold uppercase tracking-[0.32em] text-neutral-800">
              Valeria
            </span>
            <span class="block text-[10px] uppercase tracking-[0.26em] text-neutral-500">
              Artist Portfolio
            </span>
          </div>
        </div>

        <nav class="hidden items-center gap-6 text-[11px] uppercase tracking-[0.22em] text-neutral-500 md:flex">
          <a href="#about" class="transition hover:text-black">О проекте</a>
          <a href="#gallery" class="transition hover:text-black">Галерея</a>
          <a href="#interview" class="transition hover:text-black">Манифест</a>
          <a href="#articles" class="transition hover:text-black">Серии</a>
          <a href="#contact" class="transition hover:text-black">Контакт</a>
        </nav>

        <a
          href="#contact"
          class="hidden text-[11px] uppercase tracking-[0.25em] text-neutral-700 transition hover:text-black md:inline-flex"
        >
          Написать
        </a>
      </div>
    </Container>
  </header>

  <section class="dark-grain relative isolate overflow-hidden bg-[#171210] text-white min-h-[680px] h-[88svh] max-h-[980px]">
    <picture class="absolute inset-0">
      <source srcset="/images/test2.jpg" media="(max-width: 767px)" />
      <img
        src="/images/test1.jpg"
        alt="Портрет и живописные работы Валерии"
        class="h-full w-full object-cover object-center md:w-[58%] md:scale-[1.02] md:object-[42%_28%]"
      />
    </picture>

    <div class="pointer-events-none absolute inset-y-0 left-[18%] hidden w-32 bg-[radial-gradient(50%_50%_at_50%_50%,rgba(244,212,177,0.14)_0%,rgba(244,212,177,0.04)_55%,rgba(244,212,177,0)_100%)] blur-3xl md:block hero-breath" />
    <div class="absolute inset-y-0 right-0 hidden w-[50%] bg-[linear-gradient(180deg,rgba(30,23,19,0.76)_0%,rgba(22,17,15,0.88)_100%)] md:block" />
    <div class="absolute inset-y-0 right-[34%] hidden w-[28%] bg-[radial-gradient(70%_120%_at_50%_50%,rgba(22,17,15,0.42)_0%,rgba(22,17,15,0.18)_45%,rgba(22,17,15,0)_100%)] blur-2xl md:block" />
    <div class="absolute inset-0 bg-[radial-gradient(120%_120%_at_78%_40%,rgba(198,154,113,0.16)_0%,rgba(27,23,21,0)_42%)]" />
    <div class="absolute inset-0 bg-gradient-to-r from-black/34 via-black/10 to-transparent md:bg-[linear-gradient(90deg,rgba(0,0,0,0.18)_0%,rgba(0,0,0,0.06)_30%,rgba(17,13,12,0.18)_48%,rgba(20,15,13,0.54)_62%,rgba(22,17,15,0.84)_78%,rgba(22,17,15,0.96)_100%)]" />
    <div class="absolute inset-0 bg-gradient-to-t from-[#120f0d]/60 via-transparent to-transparent" />
    <div class="pointer-events-none absolute inset-y-0 right-[22%] hidden w-24 bg-[linear-gradient(180deg,rgba(255,240,222,0)_0%,rgba(255,240,222,0.18)_30%,rgba(255,240,222,0.08)_68%,rgba(255,240,222,0)_100%)] blur-2xl md:block hero-shimmer" />

    <div class="absolute inset-0 z-10">
      <Container>
        <div class="flex h-full items-end pb-14 md:grid md:grid-cols-[minmax(0,1fr)_minmax(320px,460px)] md:items-center md:gap-8 md:pb-0">
          <div class="hidden md:block" />

          <div class="section-reveal space-y-6 md:rounded-[32px] md:border md:border-white/10 md:bg-white/6 md:p-8 md:shadow-[var(--paper-shadow)] md:backdrop-blur-sm lg:p-10">
            <div aria-hidden="true" class="h-[34px]" />

            <div class="space-y-5">
              <p class="reveal-line reveal-delay-1 text-[11px] uppercase tracking-[0.35em] text-white/55">
                Цифровая галерея
              </p>

              <h1 class="font-['Panama'] text-5xl leading-[0.96] text-white sm:text-6xl md:text-[62px] lg:text-[76px]">
                <span class="reveal-line reveal-delay-1 block">Живопись, в которой</span>
                <span class="reveal-line reveal-delay-2 block">тишина становится</span>
                <span class="reveal-line reveal-delay-3 block">формой памяти.</span>
              </h1>

              <p class="reveal-line reveal-delay-3 max-w-xl text-sm leading-7 text-white/82 md:text-base">
                Пространство избранных работ Валерии: мягкий свет, многослойная
                фактура и внутреннее напряжение, которое остается с тобой дольше
                одного взгляда.
              </p>
            </div>

            <div class="flex flex-col gap-6 pt-2">
              <div class="reveal-line reveal-delay-4 flex flex-wrap gap-4">
                <a
                  href="#gallery"
                  class="inline-flex items-center justify-center border border-white/70 px-7 py-3 text-[11px] uppercase tracking-[0.28em] text-white transition hover:bg-white hover:text-black"
                >
                  Смотреть работы
                  <span class="ml-2 text-base">→</span>
                </a>

                <a
                  href="#about"
                  class="inline-flex items-center justify-center px-2 py-3 text-[11px] uppercase tracking-[0.28em] text-white/70 transition hover:text-white"
                >
                  Читать историю
                </a>
              </div>

              <p class="reveal-line reveal-delay-4 max-w-xs border-l border-white/20 pl-4 text-sm italic leading-6 text-white/68">
                Не каталог услуг, а выставочное пространство о свете, паузе и
                личном ощущении цвета.
              </p>
            </div>
          </div>
        </div>
      </Container>

      <div class="pointer-events-none absolute bottom-6 left-4 text-[42px] font-semibold uppercase tracking-[0.32em] text-white/8 md:left-8 md:text-[110px]">
        Selected Works
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-breath {
  animation: heroBreath 9s ease-in-out infinite;
}

.hero-shimmer {
  animation: heroShimmer 10s ease-in-out infinite;
}

@keyframes heroBreath {
  0%,
  100% {
    transform: translate3d(0, 0, 0) scale(1);
    opacity: 0.72;
  }

  50% {
    transform: translate3d(10px, -8px, 0) scale(1.06);
    opacity: 1;
  }
}

@keyframes heroShimmer {
  0%,
  100% {
    transform: translateX(-18px);
    opacity: 0.2;
  }

  50% {
    transform: translateX(18px);
    opacity: 0.42;
  }
}

@media (prefers-reduced-motion: reduce) {
  .hero-breath,
  .hero-shimmer {
    animation: none;
  }
}
</style>
