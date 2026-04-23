<!-- <script setup lang="ts">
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
                class="inline-flex items-center justify-center border border-black/25 px-6 py-3 text-[12px] uppercase tracking-[0.28em] text-neutral-800 transition hover:border-black hover:bg-black hover:text-white"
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

</style> -->

<script setup lang="ts">
import { computed, ref } from 'vue'
import Container from '~/shared/ui/Container.vue'

interface StoryChapter {
  id: string
  number: string
  label: string
  title: string
  body: string
  note: string
  image: string
  position: string
  scale: string
  background: string
  glow: string
  accent: string
}

const chapters: StoryChapter[] = [
  {
    id: 'origin',
    number: '01',
    label: 'Свет',
    title: 'История начинается с ощущения, а не с эскиза.',
    body: 'Каждая работа рождается из тихого эмоционального импульса: цвета, света и внутреннего ритма, который нельзя придумать заранее.',
    note: 'Важнее поймать состояние, чем повторить форму.',
    image: '/images/story-1-01.jpg',
    position: '48% 24%',
    scale: '175%',
    background: 'radial-gradient(160% 140% at 0% 0%, #fff8ef 0%, #f6eee1 42%, #efe2d0 100%)',
    glow: 'radial-gradient(60% 60% at 50% 50%, rgba(232, 187, 122, 0.55) 0%, rgba(232, 187, 122, 0.18) 58%, rgba(232, 187, 122, 0) 100%)',
    accent: '#d4aa72',
  },
  {
    id: 'texture',
    number: '02',
    label: 'Фактура',
    title: 'Я работаю слоями, чтобы у изображения был воздух.',
    body: 'Фактура строится постепенно: от мягкой подложки к акценту. Это позволяет картине дышать и меняться в зависимости от света в пространстве.',
    note: 'Тонкие переходы делают эмоцию глубже.',
    image: '/images/story-2-01.jpg',
    position: '46% 18%',
    scale: '180%',
    background: 'radial-gradient(160% 140% at 0% 0%, #fff7f2 0%, #f4e7e2 44%, #ecd9d3 100%)',
    glow: 'radial-gradient(60% 60% at 50% 50%, rgba(205, 158, 150, 0.42) 0%, rgba(205, 158, 150, 0.14) 58%, rgba(205, 158, 150, 0) 100%)',
    accent: '#c9948b',
  },
  {
    id: 'silence',
    number: '03',
    label: 'Тишина',
    title: 'Тишина в кадре так же важна, как и детали.',
    body: 'Я намеренно оставляю паузы и свободные зоны, чтобы взгляд мог остановиться и увидеть главное без визуального шума.',
    note: 'Свободное пространство направляет внимание мягче любого контраста.',
    image: '/images/story-3-01.jpg',
    position: '52% 26%',
    scale: '170%',
    background: 'radial-gradient(160% 140% at 0% 0%, #fff5f2 0%, #f1e1de 44%, #e8d2cf 100%)',
    glow: 'radial-gradient(60% 60% at 50% 50%, rgba(199, 140, 139, 0.46) 0%, rgba(199, 140, 139, 0.15) 58%, rgba(199, 140, 139, 0) 100%)',
    accent: '#bd8484',
  },
  {
    id: 'contrast',
    number: '04',
    label: 'Контраст',
    title: 'Свет и тень у меня всегда ведут диалог.',
    body: 'Контраст в работах не про драму ради драмы, а про глубину. Он помогает сохранить интимность даже в крупных форматах.',
    note: 'Нежность и характер могут существовать в одной композиции.',
    image: '/images/story-4-01.jpg',
    position: '50% 24%',
    scale: '185%',
    background: 'radial-gradient(160% 140% at 0% 0%, #fff2ef 0%, #eedbd9 43%, #dfc5c4 100%)',
    glow: 'radial-gradient(60% 60% at 50% 50%, rgba(187, 118, 126, 0.5) 0%, rgba(187, 118, 126, 0.17) 58%, rgba(187, 118, 126, 0) 100%)',
    accent: '#a96f73',
  },
  {
    id: 'memory',
    number: '05',
    label: 'Память',
    title: 'Я хочу, чтобы картина оставалась в памяти дольше взгляда.',
    body: 'Для меня важен эффект послевкусия: когда зритель уходит, но образ и настроение продолжают жить внутри как личное воспоминание.',
    note: 'Хорошая работа не кричит, она остается рядом.',
    image: '/images/story-5-01.jpg',
    position: '50% 20%',
    scale: '178%',
    background: 'radial-gradient(160% 140% at 0% 0%, #fff0ee 0%, #ead4d4 43%, #d8b8b9 100%)',
    glow: 'radial-gradient(60% 60% at 50% 50%, rgba(176, 96, 111, 0.54) 0%, rgba(176, 96, 111, 0.18) 58%, rgba(176, 96, 111, 0) 100%)',
    accent: '#9e5f69',
  },
]

const defaultChapter = chapters[0]!
const activeIndex = ref(0)

const activeChapter = computed<StoryChapter>(() => chapters[activeIndex.value] ?? defaultChapter)

const storyDigitStyle = computed(() => ({
  backgroundImage: `url('${activeChapter.value.image}')`,
  backgroundPosition: activeChapter.value.position,
  backgroundSize: activeChapter.value.scale,
}))

const storySectionStyle = computed(() => ({
  backgroundImage: activeChapter.value.background,
}))

const storyGlowStyle = computed(() => ({
  backgroundImage: activeChapter.value.glow,
}))

const storyAccentStyle = computed(() => ({
  color: activeChapter.value.accent,
}))

function selectChapter(index: number) {
  activeIndex.value = index
}
</script>

<template>
  <section
    id="about"
    :style="storySectionStyle"
    class="paper-grain scroll-mt-6 overflow-hidden py-24 transition-[background-image] duration-700 ease-out md:py-32 section-reveal"
  >
    <Container>
      <div class="grid gap-14 lg:grid-cols-[minmax(0,440px)_minmax(0,1fr)] lg:items-center xl:gap-20">
        <div class="relative flex justify-center pb-10 lg:justify-start lg:pb-24">
          <transition name="glow-shift" mode="out-in">
            <div
              :key="`${activeChapter.id}-glow`"
              :style="storyGlowStyle"
              class="pointer-events-none absolute left-1/2 top-0 h-60 w-60 -translate-x-1/2 rounded-full blur-3xl lg:left-16 lg:translate-x-0"
            />
          </transition>

          <div class="relative">
            <transition name="digit-shift" mode="out-in">
              <span
                :key="activeChapter.id"
                :style="storyDigitStyle"
                class="inline-block bg-cover bg-no-repeat text-[230px] font-semibold leading-none text-transparent bg-clip-text drop-shadow-[0_12px_24px_rgba(0,0,0,0.08)] sm:text-[280px] md:text-[330px] lg:text-[380px]"
              >
                {{ activeChapter.number }}
              </span>
            </transition>
          </div>
        </div>

        <div class="relative lg:pl-4">
          <div class="absolute -left-6 top-8 hidden h-24 w-px bg-black/10 lg:block" />

          <div class="max-w-2xl">
            <p class="soft-divider pb-4 text-[11px] uppercase tracking-[0.35em] text-neutral-500">
              О языке работ
            </p>

            <div class="mt-5 min-h-[8.6rem] sm:min-h-[10rem] lg:min-h-[11.75rem]">
              <transition name="copy-fade" mode="out-in">
                <h2
                  :key="`${activeChapter.id}-title`"
                  class="max-w-2xl font-['Panama'] text-4xl leading-[1.02] text-neutral-900 sm:text-5xl lg:text-6xl"
                >
                  {{ activeChapter.title }}
                </h2>
              </transition>
            </div>

            <div class="mt-8 min-h-[6.5rem] sm:min-h-[7rem] lg:min-h-[8rem]">
              <transition name="copy-fade" mode="out-in">
                <p
                  :key="`${activeChapter.id}-body`"
                  class="max-w-xl text-base leading-8 text-neutral-700"
                >
                  {{ activeChapter.body }}
                </p>
              </transition>
            </div>

            <div class="mt-8 flex flex-wrap gap-3">
              <button
                v-for="(chapter, index) in chapters"
                :key="chapter.id"
                type="button"
                @click="selectChapter(index)"
                :aria-pressed="index === activeIndex"
                class="group inline-flex items-center gap-2 rounded-full border px-4 py-2 text-[11px] tracking-[0.24em] uppercase transition"
                :class="index === activeIndex
                  ? 'border-black bg-black text-white shadow-[0_18px_34px_rgba(34,24,18,0.14)]'
                  : 'border-black/15 bg-white/70 text-neutral-700 hover:-translate-y-0.5 hover:border-black/40 hover:text-black hover:shadow-[0_16px_30px_rgba(34,24,18,0.08)]'"
              >
                <span class="font-semibold">{{ chapter.number }}</span>
                <span class="opacity-75 group-hover:opacity-100">{{ chapter.label }}</span>
              </button>
            </div>

            <div class="mt-8 min-h-[4rem] sm:min-h-[4.5rem]">
              <transition name="copy-fade" mode="out-in">
                <p
                  :key="`${activeChapter.id}-note`"
                  class="max-w-lg border-l border-black/15 pl-4 text-sm italic leading-7 text-neutral-600"
                >
                  {{ activeChapter.note }}
                </p>
              </transition>
            </div>

            <div class="mt-10 flex flex-col gap-6 sm:flex-row sm:items-center">
              <a
                href="#gallery"
                class="inline-flex items-center justify-center border border-black/25 px-6 py-3 text-[12px] uppercase tracking-[0.28em] text-neutral-800 transition hover:border-black hover:bg-black hover:text-white"
              >
                Перейти в галерею
                <span class="ml-3 text-base">→</span>
              </a>

              <p class="max-w-sm text-sm italic leading-7 text-neutral-500">
                Эта секция работает как короткий маршрут по внутренней логике работ: от света и фактуры к памяти и послевкусию.
              </p>
            </div>

            <p
              :style="storyAccentStyle"
              class="pointer-events-none mt-10 text-[40px] font-semibold uppercase tracking-[0.32em] opacity-[0.18] sm:text-[56px]"
            >
              {{ activeChapter.label }}
            </p>
          </div>
        </div>
      </div>
    </Container>
  </section>
</template>

<style scoped>
.digit-shift-enter-active,
.digit-shift-leave-active {
  transition: opacity 380ms ease, transform 420ms ease;
}

.digit-shift-enter-from,
.digit-shift-leave-to {
  opacity: 0;
  transform: translateY(12px) scale(0.98);
}

.glow-shift-enter-active,
.glow-shift-leave-active {
  transition: opacity 480ms ease, transform 520ms ease;
}

.glow-shift-enter-from,
.glow-shift-leave-to {
  opacity: 0;
  transform: translateY(8px) scale(0.9);
}

.copy-fade-enter-active,
.copy-fade-leave-active {
  transition: opacity 300ms ease, transform 320ms ease;
}

.copy-fade-enter-from,
.copy-fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}

@media (prefers-reduced-motion: reduce) {
  .digit-shift-enter-active,
  .digit-shift-leave-active,
  .glow-shift-enter-active,
  .glow-shift-leave-active,
  .copy-fade-enter-active,
  .copy-fade-leave-active {
    transition: none;
  }
}
</style>
