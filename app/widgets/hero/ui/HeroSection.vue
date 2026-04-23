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
          class="hidden items-center justify-center border border-black/20 px-5 py-2 text-[11px] uppercase tracking-[0.25em] text-neutral-700 transition hover:border-black hover:bg-black hover:text-white md:inline-flex"
        >
          Написать
        </a>
      </div>
    </Container>
  </header>

  <section class="paper-grain relative isolate overflow-hidden bg-[#c8b4b3] text-[#241c1a] min-h-[620px] h-[calc(100svh-73px)] max-h-[860px]">
    <picture class="absolute inset-0">
      <img
        src="/images/test1.jpg"
        alt="Портрет и живописные работы Валерии"
        class="h-full w-full object-cover object-center md:w-[57%] md:scale-[1.01] md:object-[42%_28%]"
      />
    </picture>

    <div class="absolute inset-0 bg-[linear-gradient(180deg,rgba(20,16,15,0.18)_0%,rgba(20,16,15,0.34)_100%)] md:bg-[linear-gradient(90deg,rgba(0,0,0,0.16)_0%,rgba(0,0,0,0.04)_34%,rgba(198,180,179,0.16)_47%,rgba(200,180,179,0.96)_58%,rgba(200,180,179,1)_100%)]" />
    <div class="absolute inset-y-0 right-0 hidden w-[46%] bg-[linear-gradient(180deg,#d4c1bf_0%,#c4adad_52%,#b89f9f_100%)] md:block" />
    <div class="absolute inset-y-0 right-[38%] hidden w-[16%] bg-[linear-gradient(90deg,rgba(32,25,23,0.22)_0%,rgba(196,174,173,0.36)_48%,rgba(196,174,173,0)_100%)] blur-xl md:block" />
    <div class="pointer-events-none absolute right-[12%] top-[12%] hidden h-72 w-72 rounded-full bg-[radial-gradient(50%_50%_at_50%_50%,rgba(255,244,239,0.36)_0%,rgba(255,244,239,0.16)_56%,rgba(255,244,239,0)_100%)] blur-3xl md:block hero-breath" />
    <div class="absolute inset-0 bg-gradient-to-t from-[#2a201e]/34 via-transparent to-transparent md:from-transparent" />

    <div class="absolute inset-0 z-10">
      <Container>
        <div class="flex h-full items-end pb-8 pt-10 md:grid md:grid-cols-[minmax(0,1fr)_minmax(330px,500px)] md:items-center md:gap-8 md:py-8 lg:grid-cols-[minmax(0,1fr)_minmax(380px,540px)]">
          <div class="hidden md:block" />

          <div class="section-reveal max-w-[620px] space-y-5 rounded-[28px] border border-white/28 bg-[#d7c5c2]/88 p-6 shadow-[0_24px_70px_rgba(45,34,31,0.14)] backdrop-blur-sm md:rounded-none md:border-0 md:bg-transparent md:p-0 md:shadow-none md:backdrop-blur-none">
            <div aria-hidden="true" class="hidden h-[18px] md:block" />

            <div class="space-y-4 md:space-y-5">
              <p class="reveal-line reveal-delay-1 text-[11px] uppercase tracking-[0.35em] text-[#5f4b4a]">
                Цифровая галерея
              </p>

              <h1 class="font-['Panama'] text-[clamp(42px,7.6vw,76px)] leading-[0.96] text-[#241c1a] md:text-[clamp(50px,5vw,70px)] xl:text-[76px]">
                <span class="reveal-line reveal-delay-1 block">Живопись, в которой</span>
                <span class="reveal-line reveal-delay-2 block">тишина становится</span>
                <span class="reveal-line reveal-delay-3 block">формой памяти.</span>
              </h1>

              <p class="reveal-line reveal-delay-3 max-w-xl text-sm leading-7 text-[#4a3a37] md:text-base">
                Пространство избранных работ Валерии: мягкий свет, многослойная
                фактура и внутреннее напряжение, которое остается с тобой дольше
                одного взгляда.
              </p>
            </div>

            <div class="flex flex-col gap-5 pt-1">
              <div class="reveal-line reveal-delay-4 flex flex-wrap gap-4">
                <a
                  href="#gallery"
                  class="inline-flex items-center justify-center border border-[#3b2e2b]/70 px-7 py-3 text-[11px] uppercase tracking-[0.28em] text-[#241c1a] transition hover:bg-[#241c1a] hover:text-[#f8f2e8]"
                >
                  Смотреть работы
                  <span class="ml-2 text-base">→</span>
                </a>

                <a
                  href="#about"
                  class="inline-flex items-center justify-center border border-[#3b2e2b]/28 px-6 py-3 text-[11px] uppercase tracking-[0.28em] text-[#5f4b4a] transition hover:border-[#241c1a] hover:bg-[#241c1a] hover:text-[#f8f2e8]"
                >
                  Читать историю
                </a>
              </div>

              <p class="reveal-line reveal-delay-4 max-w-xs border-l border-[#6d5551]/26 pl-4 text-sm italic leading-6 text-[#5f4b4a]">
                Не каталог услуг, а выставочное пространство о свете, паузе и
                личном ощущении цвета.
              </p>
            </div>
          </div>
        </div>
      </Container>

      <div class="pointer-events-none absolute bottom-5 left-4 text-[42px] font-semibold uppercase tracking-[0.32em] text-[#241c1a]/14 md:left-8 md:text-[clamp(76px,7vw,116px)]">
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
