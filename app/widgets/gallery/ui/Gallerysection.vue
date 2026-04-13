<!-- <script setup lang="ts">
import Container from '~/shared/ui/Container.vue'
</script>

<template>
  <section id="gallery" class="bg-[#f9f9f9] py-16 scroll-mt-6">
    <Container>
      <div class="space-y-8">
        <h2 class="text-sm md:text-xl font-semibold tracking-[0.25em] uppercase text-black">
          Check my<br />
          gallery:
        </h2>

        <div class="grid grid-cols-2 md:grid-cols-4 gap-x-4 gap-y-2 md:auto-rows-[180px] md:grid-flow-dense">
          <div class="overflow-hidden md:row-span-1 group">
            <img
                src="/images/1.jpg"
                alt="Tattoo artwork 1"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
          <div class="overflow-hidden md:row-span-2 group">
            <img
                src="/images/2.jpg"
                alt="Tattoo artwork 2"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
          <div class="overflow-hidden md:row-span-1 group">
            <img
                src="/images/3.jpg"
                alt="Tattoo artwork 3"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
          <div class="overflow-hidden md:row-span-2 group">
            <img
                src="/images/4.jpg"
                alt="Tattoo artwork 4"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
          <div class="overflow-hidden md:row-span-2 group">
            <img
                src="/images/5.jpg"
                alt="Tattoo artwork 5"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
          <div class="overflow-hidden md:row-span-2 group">
            <img
                src="/images/7.jpg"
                alt="Tattoo artwork 7"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
          <div class="overflow-hidden md:row-span-1 group">
            <img
                src="/images/8.jpg"
                alt="Tattoo artwork 8"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>

          <div class="overflow-hidden md:row-span-1 group">
            <img
                src="/images/6.jpg"
                alt="Tattoo artwork 6"
                class="w-full h-full object-cover transition-transform duration-300 ease-out group-hover:scale-105 cursor-zoom-in"
            />
          </div>
        </div>

        <div class="mt-8 flex justify-center">
          <button class="inline-flex items-center px-6 py-3 text-xs md:text-sm tracking-[0.25em] uppercase border border-black text-gray-800 hover:bg-black hover:text-white transition">
            View full gallery
            <span class="ml-2 text-[10px]">→</span>
          </button>
        </div>
        </div>
    </Container>
  </section>
</template>

<style scoped lang="scss">

</style> -->


<script setup lang="ts">
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import Container from '~/shared/ui/Container.vue'

interface Artwork {
  id: number
  image: string
  alt: string
  title: string
  meta: string
  mood: string
  layoutClass: string
  imageClass?: string
}

const artworks: Artwork[] = [
  { id: 1, image: '/images/1VS.jpg', alt: 'Живописная работа 1', title: 'Теплая тишина', meta: 'Холст, масло', mood: 'мягкий свет', layoutClass: 'md:col-[1/5] md:row-[1/3]', imageClass: 'object-[50%_44%]' },
  { id: 2, image: '/images/2VS.jpg', alt: 'Живописная работа 2', title: 'Вечерний импульс', meta: 'Холст, масло', mood: 'тихое напряжение', layoutClass: 'md:col-[1/5] md:row-[3/8]', imageClass: 'object-[48%_42%]' },
  { id: 3, image: '/images/3VS.jpg', alt: 'Живописная работа 3', title: 'След света', meta: 'Смешанная техника', mood: 'воздух и пауза', layoutClass: 'md:col-[1/5] md:row-[8/10]', imageClass: 'object-[50%_46%]' },
  { id: 4, image: '/images/4VS.jpg', alt: 'Живописная работа 4', title: 'Нежный контраст', meta: 'Холст, масло', mood: 'внутренний ритм', layoutClass: 'md:col-[5/9] md:row-[1/6]', imageClass: 'object-[50%_24%]' },
  { id: 5, image: '/images/5VS.jpg', alt: 'Живописная работа 5', title: 'Память цвета', meta: 'Холст, масло', mood: 'послевкусие', layoutClass: 'md:col-[5/9] md:row-[6/10]', imageClass: 'object-[50%_28%]' },
  { id: 6, image: '/images/6VS.jpg', alt: 'Живописная работа 6', title: 'Бархатная пауза', meta: 'Смешанная техника', mood: 'глубокая тишина', layoutClass: 'md:col-[9/13] md:row-[1/4]', imageClass: 'object-[50%_50%]' },
  { id: 7, image: '/images/7VS.jpg', alt: 'Живописная работа 7', title: 'Внутреннее цветение', meta: 'Холст, масло', mood: 'хрупкое тепло', layoutClass: 'md:col-[9/13] md:row-[4/6]', imageClass: 'object-[50%_44%]' },
  { id: 8, image: '/images/8VS.jpg', alt: 'Живописная работа 8', title: 'Уходящее эхо', meta: 'Холст, масло', mood: 'тихая память', layoutClass: 'md:col-[9/13] md:row-[6/10]', imageClass: 'object-[50%_38%]' },
]

const activeIndex = ref<number | null>(null)

const isOpen = computed(() => activeIndex.value !== null)
const activeArtwork = computed(() => {
  if (activeIndex.value === null) {
    return null
  }

  return artworks[activeIndex.value] ?? null
})

function openLightbox(index: number) {
  activeIndex.value = index
}

function closeLightbox() {
  activeIndex.value = null
}

function showPrev() {
  if (activeIndex.value === null) {
    return
  }

  activeIndex.value = (activeIndex.value - 1 + artworks.length) % artworks.length
}

function showNext() {
  if (activeIndex.value === null) {
    return
  }

  activeIndex.value = (activeIndex.value + 1) % artworks.length
}

watch(isOpen, (value) => {
  if (!import.meta.client) {
    return
  }

  document.body.style.overflow = value ? 'hidden' : ''
})

onBeforeUnmount(() => {
  if (!import.meta.client) {
    return
  }

  document.body.style.overflow = ''
})
</script>

<template>
  <section
    id="gallery"
    class="paper-grain section-reveal scroll-mt-6 py-20 md:py-24 bg-[radial-gradient(140%_140%_at_100%_0%,#f3ebe0_0%,#f8f5ef_45%,#fcfbf8_100%)]"
  >
    <Container>
      <div class="relative space-y-10">
        <div class="pointer-events-none absolute -top-2 right-0 hidden text-[96px] font-semibold uppercase tracking-[0.24em] text-black/[0.04] lg:block">
          Archive
        </div>

        <div class="flex flex-col gap-4 md:flex-row md:items-end md:justify-between">
          <div class="space-y-3">
            <p class="soft-divider pb-4 text-[11px] uppercase tracking-[0.34em] text-neutral-500">
              Selected works
            </p>
            <h2 class="font-['Panama'] text-4xl sm:text-5xl leading-[1.03] text-neutral-900">
              Галерея работ,
              <span class="block">собранная как серия состояний.</span>
            </h2>
          </div>

          <p class="max-w-md text-sm leading-7 text-neutral-600">
            Здесь важна не только каждая отдельная работа, но и то, как они
            звучат рядом друг с другом: через ритм, масштаб, свет и паузы.
          </p>
        </div>

        <div class="gallery-grid grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-12 md:auto-rows-[72px] lg:auto-rows-[86px]">
          <button
            v-for="(artwork, index) in artworks"
            :key="artwork.id"
            type="button"
            @click="openLightbox(index)"
            :class="['gallery-card group relative overflow-hidden bg-white/85 p-2 text-left shadow-[0_16px_40px_rgba(48,33,20,0.06)] focus:outline-none focus-visible:ring-2 focus-visible:ring-black/60 md:p-3', artwork.layoutClass]"
            :aria-label="`Открыть работу ${artwork.title}`"
          >
            <div class="h-full overflow-hidden bg-[#f3eee7]">
              <img
                :src="artwork.image"
                :alt="artwork.alt"
                :class="['h-full w-full bg-[#f3eee7] object-cover transition-transform duration-700 ease-out group-hover:scale-[1.05]', artwork.imageClass ?? 'object-center']"
              />
            </div>

            <div class="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/65 via-black/10 to-transparent opacity-0 transition-opacity duration-300 group-hover:opacity-100" />
            <div class="pointer-events-none absolute inset-0 ring-1 ring-inset ring-white/0 transition duration-500 group-hover:ring-white/25" />

            <div class="pointer-events-none absolute inset-x-0 bottom-0 p-3 text-white translate-y-3 opacity-0 transition-all duration-300 group-hover:translate-y-0 group-hover:opacity-100">
              <p class="text-xs uppercase tracking-[0.24em] text-white/80">{{ artwork.meta }}</p>
              <p class="mt-1 text-base font-medium">{{ artwork.title }}</p>
              <p class="mt-1 text-xs uppercase tracking-[0.22em] text-white/70">{{ artwork.mood }}</p>
            </div>
          </button>
        </div>

        <div class="mt-8 flex justify-center">
          <a
            href="#contact"
            class="inline-flex items-center px-7 py-3 text-xs tracking-[0.25em] uppercase border border-black text-neutral-800 hover:bg-black hover:text-white transition"
          >
            Перейти к диалогу
            <span class="ml-2 text-[11px]">→</span>
          </a>
        </div>
      </div>
    </Container>

    <Teleport to="body">
      <div
        v-if="isOpen && activeArtwork"
        class="fixed inset-0 z-50 bg-black/90 backdrop-blur-sm"
        role="dialog"
        aria-modal="true"
        aria-label="Просмотр работы"
        @click.self="closeLightbox"
      >
        <button
          type="button"
          class="absolute right-4 top-4 z-10 h-10 w-10 rounded-full border border-white/30 text-white/90 hover:bg-white/10 transition"
          aria-label="Закрыть просмотр"
          @click="closeLightbox"
        >
          ✕
        </button>

        <div class="flex h-full w-full items-center justify-center px-4 py-14 md:px-12">
          <button
            type="button"
            class="mr-3 h-10 w-10 shrink-0 rounded-full border border-white/30 text-white hover:bg-white/10 transition"
            aria-label="Предыдущая работа"
            @click="showPrev"
          >
            ←
          </button>

          <div class="w-full max-w-5xl">
            <img
              :src="activeArtwork.image"
              :alt="activeArtwork.alt"
              class="max-h-[74vh] w-full object-contain"
            />

            <div class="mt-5 flex flex-col gap-1 text-white md:flex-row md:items-end md:justify-between">
              <p class="text-xl font-medium">{{ activeArtwork.title }}</p>
              <div class="space-y-1 text-sm uppercase tracking-[0.24em] text-white/75 md:text-right">
                <p>{{ activeArtwork.meta }}</p>
                <p>{{ activeArtwork.mood }}</p>
              </div>
            </div>
          </div>

          <button
            type="button"
            class="ml-3 h-10 w-10 shrink-0 rounded-full border border-white/30 text-white hover:bg-white/10 transition"
            aria-label="Следующая работа"
            @click="showNext"
          >
            →
          </button>
        </div>
      </div>
    </Teleport>
  </section>
</template>

<style scoped>
.gallery-grid:hover .gallery-card:not(:hover) {
  opacity: 0.76;
  transform: scale(0.992);
}

.gallery-card {
  backface-visibility: hidden;
  transform: translateZ(0);
  transition: transform 450ms ease, opacity 400ms ease, box-shadow 450ms ease;
}

.gallery-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 22px 60px rgba(44, 31, 20, 0.16);
}

@media (prefers-reduced-motion: reduce) {
  .gallery-grid:hover .gallery-card:not(:hover) {
    opacity: 1;
    transform: none;
  }

  .gallery-card,
  .gallery-card:hover {
    transition: none;
    transform: none;
    box-shadow: none;
  }
}
</style>
