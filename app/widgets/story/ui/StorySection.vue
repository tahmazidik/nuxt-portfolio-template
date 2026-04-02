<script setup lang="ts">
import Container from '~/shared/ui/Container.vue'

const storyDetails = [
  'Работаю на пересечении эмоции, фактуры и тонких цветовых состояний.',
  'Создаю каждую работу как воспоминание, в которое хочется войти.',
]

const storyDigitStyle = {
  backgroundImage: "url('/images/story-2-01.jpg')",
  backgroundPosition: '46% 18%',
  backgroundSize: '180%',
}
</script>

<template>
  <section
    id="about"
    class="scroll-mt-6 overflow-hidden bg-[linear-gradient(180deg,#fffdf8_0%,#f5f0e8_100%)] py-24 md:py-32"
  >
    <Container>
      <div class="grid gap-16 lg:grid-cols-[minmax(0,420px)_minmax(0,1fr)] lg:items-center xl:gap-20">
        <div class="relative flex justify-center pb-8 lg:justify-start lg:pb-24">
          <div class="absolute left-1/2 top-6 h-48 w-48 -translate-x-1/2 rounded-full bg-black/5 blur-3xl lg:left-20 lg:translate-x-0" />

          <div class="relative">
            <span
              :style="storyDigitStyle"
              class="inline-block bg-cover bg-center bg-no-repeat text-[220px] font-semibold leading-none text-transparent bg-clip-text sm:text-[260px] md:text-[320px] lg:text-[360px]"
            >
              01
            </span>
          </div>
        </div>

        <div class="relative lg:pl-4">
          <div class="absolute -left-6 top-8 hidden h-24 w-px bg-black/10 lg:block" />

          <div class="max-w-2xl">
            <p class="text-[11px] uppercase tracking-[0.35em] text-neutral-500">
              Обо мне
            </p>

            <h2 class="mt-5 max-w-2xl font-['Panama'] text-4xl leading-[1.02] text-neutral-900 sm:text-5xl lg:text-6xl">
              Я создаю визуальные истории, в которых есть близость, фактура и тихая кинематографичность.
            </h2>

            <p class="mt-8 max-w-xl text-base leading-8 text-neutral-700">
              Всё началось с увлечения атмосферой: мягким напряжением между светом и тенью, тем, как цвет может хранить память, и тем ощущением, которое остаётся после одного взгляда на изображение.
            </p>

            <div class="mt-8 grid gap-4 sm:grid-cols-2">
              <p
                v-for="detail in storyDetails"
                :key="detail"
                class="border-t border-black/10 pt-4 text-sm leading-7 text-neutral-600"
              >
                {{ detail }}
              </p>
            </div>

            <div class="mt-10 flex flex-col gap-6 sm:flex-row sm:items-center">
              <a
                href="#gallery"
                class="inline-flex items-center text-[13px] uppercase tracking-[0.28em] text-neutral-800 transition hover:text-black"
              >
                Перейти в галерею
                <span class="ml-3 text-base">→</span>
              </a>

              <p class="max-w-sm text-sm italic leading-7 text-neutral-500">
                Каждая коллекция начинается с чувства и превращается в кадр, в котором хочется остаться.
              </p>
            </div>
          </div>
        </div>
      </div>
    </Container>
  </section>
</template>

<style scoped lang="scss">

</style>
