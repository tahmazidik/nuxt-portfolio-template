<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'

const series = [
  {
    id: '01',
    title: 'Город и воздух',
    subtitle: 'Пленэрные наблюдения: архитектура, расстояние и цвет большого неба.',
    image: '/images/favourites/2VS.jpg',
    className: 'md:col-span-7',
  },
  {
    id: '02',
    title: 'Линия человека',
    subtitle: 'Графика, в которой характер рождается из света, жеста и тишины вокруг фигуры.',
    image: '/images/favourites/4VS.jpg',
    className: 'md:col-span-5',
  },
  {
    id: '03',
    title: 'Движение как память',
    subtitle: 'Академический рисунок и хрупкая пластика остановленного мгновения.',
    image: '/images/favourites/3VS.jpg',
    className: 'md:col-span-5',
  },
]
</script>

<template>
  <section id="articles" class="paper-grain scroll-reveal overflow-hidden bg-[#f2ece2] py-24 md:py-32">
    <Container>
      <div class="mb-14 grid gap-8 md:grid-cols-[1fr_0.55fr] md:items-end">
        <div>
          <p class="eyebrow text-[#762f43]">05 · Selected series</p>
          <h2 class="display-serif mt-5 max-w-3xl text-5xl leading-[0.96] sm:text-6xl lg:text-7xl">
            Три способа
            <span class="block italic text-[#762f43]">увидеть мир.</span>
          </h2>
        </div>
        <p class="max-w-sm border-l border-[#762f43]/25 pl-5 text-sm leading-7 text-[#756b63]">
          Каждая серия — отдельный ритм, материал и настроение. Вместе они раскрывают диапазон художника.
        </p>
      </div>

      <div class="grid gap-x-7 gap-y-12 md:grid-cols-12">
        <article
          v-for="(item, index) in series"
          :key="item.id"
          :class="[item.className, index === 2 ? 'md:col-start-2 md:mt-12' : '']"
          class="group"
        >
          <div class="relative overflow-hidden bg-[#ddd4c9]" :class="index === 0 ? 'aspect-[16/10]' : 'aspect-[4/5]'">
            <img :src="item.image" :alt="item.title" class="h-full w-full object-cover transition duration-700 group-hover:scale-[1.025]" />
            <span class="absolute left-4 top-4 bg-[#f7f2e9] px-3 py-2 text-[9px] font-semibold uppercase tracking-[0.28em] text-[#762f43]">Series {{ item.id }}</span>
          </div>
          <div class="grid gap-4 border-t border-[#201b18]/15 pt-5 sm:grid-cols-[1fr_1.1fr]">
            <h3 class="display-serif text-3xl leading-none">{{ item.title }}</h3>
            <p class="text-sm leading-6 text-[#756b63]">{{ item.subtitle }}</p>
          </div>
        </article>
      </div>
    </Container>
  </section>
</template>
