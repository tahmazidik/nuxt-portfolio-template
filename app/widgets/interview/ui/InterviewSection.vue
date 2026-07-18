<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'
</script>

<template>
  <section
    id="interview"
    class="dark-grain scroll-reveal relative overflow-hidden bg-[#762f43] py-24 text-[#fffaf3] md:py-36"
  >
    <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(90%_120%_at_12%_12%,rgba(255,235,216,0.13)_0%,rgba(255,235,216,0)_58%)]" />
    <div class="pointer-events-none absolute -right-10 -top-28 font-['Panama'] text-[380px] italic leading-none text-white/[0.035]">“</div>

    <Container>
      <div class="grid gap-12 lg:grid-cols-[minmax(0,1.1fr)_minmax(0,0.9fr)] lg:items-end">
        <div class="space-y-8">
          <p class="eyebrow text-[#e4b5a6]">
            03 · Manifesto
          </p>

          <blockquote class="display-serif max-w-4xl text-4xl leading-[1.08] text-[#fffaf3] sm:text-5xl lg:text-[54px]">
            «Мне важно не описывать объект буквально, а оставить в нем воздух,
            тишину и то внутреннее свечение, которое человек почувствует уже
            после взгляда».
          </blockquote>

          <p class="max-w-xl text-sm leading-7 text-white/65">
            Картина начинается там, где слова уже ничего не объясняют — и остаётся рядом как личное воспоминание.
          </p>
        </div>

        <div class="space-y-5 border-l border-white/20 pl-6 lg:pl-9">
          <p class="eyebrow text-[#e4b5a6]">
            Curatorial note
          </p>

          <p class="text-sm leading-7 text-white/65">
            Мне близка живопись, в которой остаётся пространство для собственного чувства зрителя. Я не хочу давать готовый ответ — мне важнее начать внутренний разговор.
          </p>

          <a
            href="#contact"
            class="inline-flex min-h-12 items-center justify-center border border-white/35 px-6 text-[10px] font-semibold uppercase tracking-[0.26em] text-white transition hover:bg-white hover:text-[#762f43]"
          >
            Обсудить работу
            <span class="ml-3 text-base">→</span>
          </a>
        </div>
      </div>
    </Container>
  </section>
</template>
