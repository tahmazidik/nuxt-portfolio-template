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
  <section class="bg-[#fcf8f2] py-20 md:py-28">
    <Container>
      <div class="grid gap-12 lg:grid-cols-[minmax(0,0.8fr)_minmax(0,1.2fr)] lg:gap-20">
        <div class="space-y-6">
          <p class="text-[11px] uppercase tracking-[0.35em] text-neutral-500">
            Practice notes
          </p>

          <h2 class="font-['Panama'] text-4xl leading-[1.02] text-neutral-900 sm:text-5xl">
            Каталог строится не вокруг техник, а вокруг ощущений.
          </h2>

          <p class="max-w-md text-sm leading-7 text-neutral-600">
            Этот блок можно читать как краткую кураторскую записку: три опорные
            точки, через которые раскрывается общий язык работ.
          </p>
        </div>

        <div class="space-y-5">
          <article
            v-for="point in practicePoints"
            :key="point.id"
            class="grid gap-4 border-t border-black/10 py-5 md:grid-cols-[80px_minmax(0,1fr)]"
          >
            <div class="text-[11px] font-semibold uppercase tracking-[0.3em] text-neutral-400">
              {{ point.label }}
            </div>

            <div class="space-y-3">
              <h3 class="text-2xl leading-tight text-neutral-900">
                {{ point.title }}
              </h3>
              <p class="max-w-2xl text-sm leading-7 text-neutral-600">
                {{ point.body }}
              </p>
            </div>
          </article>
        </div>
      </div>
    </Container>
  </section>
</template>
