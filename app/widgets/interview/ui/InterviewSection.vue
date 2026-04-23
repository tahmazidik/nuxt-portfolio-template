<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'
</script>

<template>
  <section
    id="interview"
    class="paper-grain relative overflow-hidden bg-[linear-gradient(135deg,#dfcfcb_0%,#cdb8b5_48%,#bfa8a6_100%)] py-24 text-[#241c1a] md:py-32"
  >
    <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(90%_120%_at_18%_18%,rgba(255,248,241,0.42)_0%,rgba(255,248,241,0.16)_38%,rgba(255,248,241,0)_62%)]" />
    <div class="pointer-events-none absolute inset-x-0 top-0 h-px bg-[#6f1d35]/18" />

    <Container>
      <div class="grid gap-12 lg:grid-cols-[minmax(0,1.1fr)_minmax(0,0.9fr)] lg:items-end">
        <div class="space-y-8">
          <p class="text-[11px] uppercase tracking-[0.35em] text-[#6a5552]">
            Manifesto
          </p>

          <blockquote class="max-w-4xl font-['Panama'] text-4xl leading-[1.04] text-[#241c1a] sm:text-5xl lg:text-6xl">
            «Мне важно не описывать объект буквально, а оставить в нем воздух,
            тишину и то внутреннее свечение, которое человек почувствует уже
            после взгляда».
          </blockquote>

          <p class="max-w-xl text-sm leading-7 text-[#51413e]">
            Эту секцию можно воспринимать как центральную интонацию сайта. Она
            связывает галерею, историю и контакт в одно выставочное высказывание.
          </p>
        </div>

        <div class="space-y-5 border-l border-[#6d5551]/22 pl-0 lg:pl-8">
          <p class="text-[11px] uppercase tracking-[0.32em] text-[#6a5552]">
            Curatorial note
          </p>

          <p class="text-sm leading-7 text-[#51413e]">
            Вместо привычного рекламного блока здесь лучше работает пауза:
            короткий манифест, который задает тон всей странице и делает сайт
            более взрослым, личным и запоминающимся.
          </p>

          <a
            href="#contact"
            class="inline-flex items-center justify-center border border-[#3b2e2b]/30 px-6 py-3 text-[11px] uppercase tracking-[0.28em] text-[#241c1a] transition hover:border-[#241c1a] hover:bg-[#241c1a] hover:text-[#f8f2e8]"
          >
            Обсудить работу
            <span class="ml-3 text-base">→</span>
          </a>
        </div>
      </div>
    </Container>
  </section>
</template>
