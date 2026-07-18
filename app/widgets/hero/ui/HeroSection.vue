<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'
</script>

<template>
  <header class="fixed inset-x-0 top-0 z-40 border-b border-[#201b18]/10 bg-[#f8f4ed]/92 backdrop-blur-xl">
    <Container>
      <div class="flex h-[72px] items-center justify-between">
        <a href="#top" class="group flex items-center gap-4" aria-label="В начало страницы">
          <span class="display-serif text-[27px] leading-none text-[#762f43] transition-transform group-hover:-rotate-3">V.</span>
          <span class="hidden border-l border-[#201b18]/15 pl-4 sm:block">
            <span class="block text-[10px] font-semibold uppercase tracking-[0.32em]">Valeria</span>
            <span class="mt-1 block text-[9px] uppercase tracking-[0.24em] text-[#756b63]">Visual artist</span>
          </span>
        </a>

        <nav class="hidden items-center gap-7 text-[10px] font-semibold uppercase tracking-[0.22em] text-[#756b63] md:flex">
          <a href="#about" class="transition hover:text-[#762f43]">Об авторе</a>
          <a href="#gallery" class="transition hover:text-[#762f43]">Работы</a>
          <a href="#interview" class="transition hover:text-[#762f43]">Манифест</a>
          <a href="#articles" class="transition hover:text-[#762f43]">Серии</a>
        </nav>

        <a href="#contact" class="solid-button min-h-[40px] px-4 sm:px-5">
          <span class="hidden sm:inline">Связаться</span><span class="sm:ml-3">↗</span>
        </a>
      </div>
    </Container>
  </header>

  <section id="top" class="paper-grain relative overflow-hidden bg-[#f4eee5] pt-[72px]">
    <div class="pointer-events-none absolute left-0 top-[72px] h-px w-full bg-[#762f43]/10" />
    <div class="pointer-events-none absolute -left-32 bottom-0 h-80 w-80 rounded-full bg-[#cba99c]/15 blur-3xl" />

    <Container>
      <div class="grid min-h-[720px] gap-12 py-12 lg:min-h-[calc(100svh-72px)] lg:grid-cols-[0.86fr_1.14fr] lg:items-center lg:gap-20 lg:py-16">
        <div class="order-2 lg:order-1 lg:-translate-y-10">
          <div class="mb-7 flex items-center gap-4">
            <span class="h-px w-12 bg-[#762f43]" />
            <p class="eyebrow text-[#762f43]">Selected works · 2024—2026</p>
          </div>

          <h1 class="display-serif max-w-[700px] text-[clamp(52px,6.5vw,96px)] leading-[0.9] text-[#201b18]">
            <span class="block">Между</span>
            <span class="block">светом</span>
            <span class="block pl-[12%] text-[1.04em] italic text-[#762f43] sm:whitespace-nowrap">и памятью.</span>
          </h1>

          <p class="mt-8 max-w-lg text-[15px] leading-7 text-[#665d56]">
            Живопись и графика Валерии — наблюдение за состояниями, которые
            трудно назвать, но невозможно забыть.
          </p>

          <div class="mt-9 flex flex-wrap items-center gap-5">
            <a href="#gallery" class="solid-button">Смотреть работы <span class="ml-5 text-base">↓</span></a>
            <a href="#about" class="text-[10px] font-semibold uppercase tracking-[0.24em] text-[#756b63] transition hover:text-[#762f43]">
              Об авторе →
            </a>
          </div>
        </div>

        <figure class="relative order-1 mx-auto w-full max-w-[720px] border border-[#201b18]/10 bg-[#e9e1d7] p-3 pb-5 shadow-[0_30px_90px_rgba(55,39,29,0.14)] sm:p-4 sm:pb-6 lg:order-2">
          <div class="relative overflow-hidden bg-[#d8d0c7]">
            <img
              src="/images/test5.jpg"
              alt="Валерия работает над произведением в мастерской"
              class="h-[430px] w-full object-cover object-[52%_50%] saturate-[0.72] sepia-[0.08] contrast-[0.96] sm:h-[540px] lg:h-[min(63vh,620px)]"
            />
          </div>

          <figcaption class="relative mt-5 flex items-start justify-between gap-6 border-t border-[#201b18]/15 pt-4">
            <div>
              <p class="display-serif text-2xl">Валерия</p>
              <p class="mt-1 text-xs leading-5 text-[#756b63]">Художник · В мастерской</p>
            </div>
            <span class="eyebrow whitespace-nowrap text-[#762f43]">Studio process · 01</span>
          </figcaption>
        </figure>
      </div>
    </Container>
  </section>
</template>
