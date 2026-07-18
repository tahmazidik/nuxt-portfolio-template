<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'

interface PracticePoint {
  id: string
  label: string
  title: string
  body: string
}

const practicePoints: PracticePoint[] = [
  {
    id: 'light',
    label: '01',
    title: 'Свет как драматургия',
    body: 'Композиция строится не только предметами, но и тем, как мягкий свет удерживает внимание и собирает настроение работы.',
  },
  {
    id: 'texture',
    label: '02',
    title: 'Фактура как глубина',
    body: 'Поверхность остается живой: тонкие слои, след кисти и паузы между ними создают ощущение воздуха и телесности материала.',
  },
  {
    id: 'memory',
    label: '03',
    title: 'Память как послевкусие',
    body: 'Главное не только то, что зритель видит сразу, а то, что остается внутри после встречи с работой.',
  },
]
</script>

<template>
  <section class="paper-grain scroll-reveal bg-[linear-gradient(135deg,#dfd1c7_0%,#d8c6bd_52%,#cfb9b2_100%)] py-24 text-[#2a211e] md:py-32">
    <Container>
      <div class="grid gap-12 lg:grid-cols-[minmax(0,0.8fr)_minmax(0,1.2fr)] lg:gap-20">
        <div class="space-y-6">
          <p class="eyebrow text-[#762f43]">
            04 · Practice notes
          </p>

          <h2 class="display-serif text-4xl leading-[1.02] text-[#2a211e] sm:text-5xl lg:text-6xl">
            Не техника определяет работу, а чувство внутри неё.
          </h2>

          <p class="max-w-md text-sm leading-7 text-[#665853]">
            Свет, поверхность и память — три нити, которые проходят через разные серии и связывают их в одно высказывание.
          </p>
        </div>

        <div class="space-y-5">
          <article
            v-for="point in practicePoints"
            :key="point.id"
            class="group grid gap-4 border-t border-[#2a211e]/15 py-6 md:grid-cols-[80px_minmax(0,1fr)]"
          >
            <div class="text-[11px] font-semibold uppercase tracking-[0.3em] text-[#762f43]">
              {{ point.label }}
            </div>

            <div class="space-y-3">
              <h3 class="display-serif text-3xl leading-tight text-[#2a211e] transition group-hover:translate-x-1">
                {{ point.title }}
              </h3>
              <p class="max-w-2xl text-sm leading-7 text-[#665853]">
                {{ point.body }}
              </p>
            </div>
          </article>
        </div>
      </div>
    </Container>
  </section>
</template>
