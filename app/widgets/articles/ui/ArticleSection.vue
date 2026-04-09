<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'

interface SeriesItem {
  id: number
  title: string
  subtitle: string
  image: string
}

const series: SeriesItem[] = [
  {
    id: 1,
    title: 'Тихие интерьеры света',
    subtitle: 'Серия о мягком напряжении между светом, тенью и пустым пространством.',
    image: '/images/article1.jpg',
  },
  {
    id: 2,
    title: 'След цвета',
    subtitle: 'Работы, в которых тон удерживает память дольше, чем сюжет.',
    image: '/images/article2.jpg',
  },
  {
    id: 3,
    title: 'Фрагменты тишины',
    subtitle: 'Наблюдения за паузой, воздухом и интимным масштабом деталей.',
    image: '/images/article3.jpg',
  },
]
</script>

<template>
  <section id="articles" class="bg-[#f4ede3] py-20 md:py-28">
    <Container>
      <div class="space-y-10">
        <div class="flex flex-col gap-4 md:flex-row md:items-end md:justify-between">
          <div class="space-y-3">
            <p class="text-[11px] uppercase tracking-[0.35em] text-neutral-500">
              Selected series
            </p>
            <h2 class="font-['Panama'] text-4xl leading-[1.03] text-neutral-900 sm:text-5xl">
              Серии и направления,
              <span class="block">из которых складывается сайт.</span>
            </h2>
          </div>

          <p class="max-w-md text-sm leading-7 text-neutral-600">
            Вместо блога здесь лучше показывать художественные линии, чтобы
            сайт воспринимался как кураторская подборка, а не как журнал.
          </p>
        </div>

        <div class="grid gap-8 md:grid-cols-3 md:gap-6">
          <article
            v-for="item in series"
            :key="item.id"
            class="group flex flex-col"
          >
            <div class="overflow-hidden bg-black/5">
              <img
                :src="item.image"
                :alt="item.title"
                class="aspect-[4/5] w-full object-cover transition-transform duration-500 ease-out group-hover:scale-105"
              />
            </div>

            <div class="space-y-3 border-t border-black/10 pt-4">
              <p class="text-[11px] uppercase tracking-[0.24em] text-neutral-500">
                Series 0{{ item.id }}
              </p>
              <h3 class="text-2xl leading-tight text-neutral-900">
                {{ item.title }}
              </h3>
              <p class="text-sm leading-7 text-neutral-600">
                {{ item.subtitle }}
              </p>
            </div>
          </article>
        </div>
      </div>
    </Container>
  </section>
</template>
