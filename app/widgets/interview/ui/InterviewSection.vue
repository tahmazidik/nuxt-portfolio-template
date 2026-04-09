<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'
</script>

<template>
  <section
    id="interview"
    class="relative overflow-hidden bg-[linear-gradient(135deg,#181311_0%,#261d19_45%,#140f0d_100%)] py-24 text-white md:py-32"
  >
    <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(90%_120%_at_20%_20%,rgba(227,188,143,0.16)_0%,rgba(20,15,13,0)_55%)]" />

    <Container>
      <div class="grid gap-12 lg:grid-cols-[minmax(0,1.1fr)_minmax(0,0.9fr)] lg:items-end">
        <div class="space-y-8">
          <p class="text-[11px] uppercase tracking-[0.35em] text-white/45">
            Manifesto
          </p>

          <blockquote class="max-w-4xl font-['Panama'] text-4xl leading-[1.04] text-white sm:text-5xl lg:text-6xl">
            «Мне важно не описывать объект буквально, а оставить в нем воздух,
            тишину и то внутреннее свечение, которое человек почувствует уже
            после взгляда».
          </blockquote>

          <p class="max-w-xl text-sm leading-7 text-white/72">
            Эту секцию можно воспринимать как центральную интонацию сайта. Она
            связывает галерею, историю и контакт в одно выставочное высказывание.
          </p>
        </div>

        <div class="space-y-5 border-l border-white/10 pl-0 lg:pl-8">
          <p class="text-[11px] uppercase tracking-[0.32em] text-white/45">
            Curatorial note
          </p>

          <p class="text-sm leading-7 text-white/68">
            Вместо привычного рекламного блока здесь лучше работает пауза:
            короткий манифест, который задает тон всей странице и делает сайт
            более взрослым, личным и запоминающимся.
          </p>

          <a
            href="#contact"
            class="inline-flex items-center pt-2 text-[11px] uppercase tracking-[0.28em] text-white transition hover:text-[#f1d3b0]"
          >
            Обсудить работу
            <span class="ml-3 text-base">→</span>
          </a>
        </div>
      </div>
    </Container>
  </section>
</template>
