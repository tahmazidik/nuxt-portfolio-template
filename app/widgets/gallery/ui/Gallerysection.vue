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
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import Container from '~/shared/ui/Container.vue'

type CategoryId = 'favourites' | 'oil' | 'painting' | 'abstractions' | 'sketches'

interface Artwork {
  id: string
  category: CategoryId
  image: string
  alt: string
  title: string
  meta: string
  mood: string
  imageClass?: string
}

interface GalleryCategory {
  id: CategoryId
  label: string
  countLabel: string
  description: string
}

interface VisibleArtwork extends Artwork {
  layoutClass: string
}

const categories: GalleryCategory[] = [
  {
    id: 'favourites',
    label: 'Избранное',
    countLabel: '8 работ',
    description: 'Короткая кураторская подборка, с которой лучше начинать знакомство.',
  },
  {
    id: 'oil',
    label: 'Масло',
    countLabel: '5 работ',
    description: 'Более плотные и фактурные работы с мягким внутренним контрастом.',
  },
  {
    id: 'painting',
    label: 'Живопись',
    countLabel: '7 работ',
    description: 'Основная живописная линия: свет, цвет и спокойная композиция.',
  },
  {
    id: 'abstractions',
    label: 'Абстракции',
    countLabel: '5 работ',
    description: 'Работы, где настроение важнее узнаваемого сюжета.',
  },
  {
    id: 'sketches',
    label: 'Эскизы',
    countLabel: '14 работ',
    description: 'Наброски и быстрые состояния, которые показывают живой процесс.',
  },
]

const layoutClasses = [
  'md:col-span-3 md:row-span-2',
  'md:col-span-3 md:row-span-3',
  'md:col-span-3 md:row-span-2',
  'md:col-span-3 md:row-span-3',
  'md:col-span-4 md:row-span-3',
  'md:col-span-4 md:row-span-2',
  'md:col-span-4 md:row-span-3',
  'md:col-span-3 md:row-span-2',
  'md:col-span-3 md:row-span-3',
  'md:col-span-3 md:row-span-2',
  'md:col-span-3 md:row-span-3',
  'md:col-span-4 md:row-span-2',
]

const imageClasses = [
  'object-[50%_44%]',
  'object-[48%_42%]',
  'object-[50%_46%]',
  'object-[50%_24%]',
  'object-[50%_28%]',
  'object-[50%_50%]',
  'object-[50%_44%]',
  'object-[50%_38%]',
]

function createArtworks(
  category: CategoryId,
  folder: string,
  files: string[],
  title: string,
  meta: string,
  mood: string
): Artwork[] {
  return files.map((file, index) => {
    const number = String(index + 1).padStart(2, '0')

    return {
      id: `${category}-${number}`,
      category,
      image: `/images/${folder}/${file}`,
      alt: `${title} ${number}`,
      title: `${title} ${number}`,
      meta,
      mood,
      imageClass: imageClasses[index % imageClasses.length],
    }
  })
}

const allArtworks: Artwork[] = [
  ...createArtworks('favourites', 'favourites', ['1VS.jpg', '2VS.jpg', '3VS.jpg', '4VS.jpg', '5VS.jpg', '6VS.jpg', '7VS.jpg', '8VS.jpg'], 'Избранная работа', 'Выбранная серия', 'тихая память'),
  ...createArtworks('oil', 'Oil', ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '7VS.jpg'], 'Работа маслом', 'Холст, масло', 'плотный свет'),
  ...createArtworks('painting', 'painting', ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg', '6.jpg', '7.jpg'], 'Живопись', 'Живописная серия', 'мягкий ритм'),
  ...createArtworks('abstractions', 'abstractions', ['1.jpg', '2.jpg', '4VS.jpg', '5VS.jpg', '6VS.jpg'], 'Абстракция', 'Абстрактная серия', 'цветовое состояние'),
  ...createArtworks('sketches', 'sketches', ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg', '6.jpg', '7.jpg', '8.jpg', '9.jpg', '10.jpg', '11.jpg', '12.jpg', '13.jpg', '14.jpg'], 'Эскиз', 'Бумага, набросок', 'живой процесс'),
]

const initialVisibleCount = 8
const activeCategory = ref<CategoryId>('favourites')
const visibleCount = ref(initialVisibleCount)
const activeIndex = ref<number | null>(null)

const activeCategoryData = computed(() => {
  return categories.find((category) => category.id === activeCategory.value) ?? categories[0]!
})

const filteredArtworks = computed(() => {
  return allArtworks.filter((artwork) => artwork.category === activeCategory.value)
})

const visibleArtworks = computed<VisibleArtwork[]>(() => {
  return filteredArtworks.value.slice(0, visibleCount.value).map((artwork, index) => ({
    ...artwork,
    layoutClass: layoutClasses[index % layoutClasses.length],
  }))
})

const canShowMore = computed(() => visibleCount.value < filteredArtworks.value.length)
const isOpen = computed(() => activeIndex.value !== null)
const activeArtwork = computed(() => {
  if (activeIndex.value === null) {
    return null
  }

  return visibleArtworks.value[activeIndex.value] ?? null
})

function selectCategory(category: CategoryId) {
  activeCategory.value = category
  visibleCount.value = initialVisibleCount
  activeIndex.value = null
}

function showMore() {
  visibleCount.value = Math.min(visibleCount.value + 6, filteredArtworks.value.length)
}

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

  activeIndex.value = (activeIndex.value - 1 + visibleArtworks.value.length) % visibleArtworks.value.length
}

function showNext() {
  if (activeIndex.value === null) {
    return
  }

  activeIndex.value = (activeIndex.value + 1) % visibleArtworks.value.length
}

function handleLightboxKeydown(event: KeyboardEvent) {
  if (!isOpen.value) {
    return
  }

  if (event.key === 'Escape') {
    closeLightbox()
  } else if (event.key === 'ArrowLeft') {
    showPrev()
  } else if (event.key === 'ArrowRight') {
    showNext()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleLightboxKeydown)
})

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
  window.removeEventListener('keydown', handleLightboxKeydown)
})
</script>

<template>
  <section
    id="gallery"
    class="paper-grain scroll-reveal section-reveal scroll-mt-6 bg-[#faf7f1] py-24 md:py-32"
  >
    <Container>
      <div class="relative space-y-10">
        <div class="pointer-events-none absolute -top-10 right-0 hidden font-['Panama'] text-[150px] italic text-[#762f43]/[0.055] lg:block">
          Archive.
        </div>

        <div class="flex flex-col gap-4 md:flex-row md:items-end md:justify-between">
          <div class="space-y-3">
            <p class="eyebrow text-[#762f43]">
              02 · Selected works
            </p>
            <h2 class="display-serif max-w-3xl text-5xl leading-[0.96] text-[#201b18] sm:text-6xl lg:text-7xl">
              Не просто каталог —
              <span class="block italic text-[#762f43]">маршрут для взгляда.</span>
            </h2>
          </div>

          <p class="max-w-sm border-l border-[#762f43]/30 pl-5 text-sm leading-7 text-[#756b63]">
            {{ activeCategoryData.description }}
          </p>
        </div>

        <div class="flex flex-wrap gap-3">
          <button
            v-for="category in categories"
            :key="category.id"
            type="button"
            :aria-pressed="category.id === activeCategory"
            class="group inline-flex items-center gap-2 border-0 border-b px-1 py-3 text-[11px] uppercase tracking-[0.22em] transition focus:outline-none focus-visible:ring-2 focus-visible:ring-[#762f43]/30"
            :class="category.id === activeCategory
              ? 'border-[#762f43] text-[#762f43]'
              : 'border-[#201b18]/15 text-[#756b63] hover:border-[#762f43]/50 hover:text-[#762f43]'"
            @click="selectCategory(category.id)"
          >
            <span>{{ category.label }}</span>
            <span class="text-[10px] opacity-60 group-hover:opacity-90">{{ category.countLabel }}</span>
          </button>
        </div>

        <div class="flex items-end justify-between gap-6 border-t border-black/10 pt-5">
          <div>
            <p class="text-[11px] uppercase tracking-[0.32em] text-neutral-400">
              {{ activeCategoryData.label }}
            </p>
            <p class="mt-2 text-sm leading-7 text-neutral-600">
              Показано {{ visibleArtworks.length }} из {{ filteredArtworks.length }} работ.
            </p>
          </div>
        </div>

        <div class="gallery-grid grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-12 md:auto-rows-[88px] lg:auto-rows-[96px]">
          <button
            v-for="(artwork, index) in visibleArtworks"
            :key="artwork.id"
            type="button"
            @click="openLightbox(index)"
            :class="['gallery-card group relative overflow-hidden bg-[#e9e1d7] p-2 text-left shadow-[0_18px_48px_rgba(48,33,20,0.07)] focus:outline-none focus-visible:ring-2 focus-visible:ring-[#762f43] md:p-3', artwork.layoutClass]"
            :aria-label="`Открыть работу ${artwork.title}`"
          >
            <div class="isolate h-full overflow-hidden bg-[#fbf8f2] p-2 md:p-3">
              <img
                :src="artwork.image"
                :alt="artwork.alt"
                :class="['h-full w-full object-contain mix-blend-multiply transition-transform duration-700 ease-out group-hover:scale-[1.025]', artwork.imageClass ?? 'object-center']"
              />
            </div>

            <div class="pointer-events-none absolute inset-0 bg-gradient-to-t from-[#32151e]/80 via-[#32151e]/5 to-transparent opacity-0 transition-opacity duration-300 group-hover:opacity-100" />
            <div class="pointer-events-none absolute inset-0 ring-1 ring-inset ring-white/0 transition duration-500 group-hover:ring-white/25" />

            <div class="pointer-events-none absolute inset-x-0 bottom-0 p-3 text-white translate-y-3 opacity-0 transition-all duration-300 group-hover:translate-y-0 group-hover:opacity-100">
              <p class="text-xs uppercase tracking-[0.24em] text-white/80">{{ artwork.meta }}</p>
              <p class="mt-1 text-base font-medium">{{ artwork.title }}</p>
              <p class="mt-1 text-xs uppercase tracking-[0.22em] text-white/70">{{ artwork.mood }}</p>
            </div>
          </button>
        </div>

        <div class="mt-8 flex justify-center">
          <button
            v-if="canShowMore"
            type="button"
            class="outline-button"
            @click="showMore"
          >
            Показать еще
            <span class="ml-2 text-[11px]">→</span>
          </button>

          <a
            v-else
            href="#contact"
            class="solid-button"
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
        class="fixed inset-0 z-50 bg-[#1d1115]/95 backdrop-blur-sm"
        role="dialog"
        aria-modal="true"
        aria-label="Просмотр работы"
        @click.self="closeLightbox"
      >
        <div class="flex h-full w-full flex-col px-4 py-5 text-[#fffaf3] md:px-8 md:py-7">
          <div class="flex items-center justify-between border-b border-white/15 pb-4">
            <p class="eyebrow text-white/55">
              {{ activeCategoryData.label }} · {{ String((activeIndex ?? 0) + 1).padStart(2, '0') }} / {{ String(visibleArtworks.length).padStart(2, '0') }}
            </p>
            <button
              type="button"
              class="text-[10px] font-semibold uppercase tracking-[0.25em] text-white/70 transition hover:text-white focus:outline-none focus-visible:ring-2 focus-visible:ring-white/40"
              aria-label="Закрыть просмотр"
              @click="closeLightbox"
            >
              Закрыть <span class="ml-3 text-base">×</span>
            </button>
          </div>

          <div class="grid min-h-0 flex-1 grid-cols-[40px_minmax(0,1fr)_40px] items-center gap-3 py-5 md:grid-cols-[64px_minmax(0,1fr)_64px] md:gap-6">
            <button
              type="button"
              class="display-serif text-4xl text-white/55 transition hover:-translate-x-1 hover:text-white focus:outline-none focus-visible:ring-2 focus-visible:ring-white/40"
              aria-label="Предыдущая работа"
              @click="showPrev"
            >
              ←
            </button>

            <figure class="mx-auto flex min-h-0 w-full max-w-5xl flex-col items-center">
              <div class="isolate flex min-h-0 max-h-[72vh] w-full items-center justify-center bg-[#eee6dc] p-2 shadow-[0_30px_90px_rgba(0,0,0,0.28)] md:p-4">
                <img
                  :src="activeArtwork.image"
                  :alt="activeArtwork.alt"
                  class="max-h-[68vh] max-w-full object-contain mix-blend-multiply"
                />
              </div>

              <figcaption class="mt-4 flex w-full flex-col gap-2 border-t border-white/15 pt-4 sm:flex-row sm:items-end sm:justify-between">
                <div>
                  <p class="display-serif text-2xl">{{ activeArtwork.title }}</p>
                  <p class="mt-1 text-xs uppercase tracking-[0.22em] text-white/50">{{ activeArtwork.meta }}</p>
                </div>
                <p class="text-xs italic text-white/55">{{ activeArtwork.mood }}</p>
              </figcaption>
            </figure>

            <button
              type="button"
              class="display-serif text-4xl text-white/55 transition hover:translate-x-1 hover:text-white focus:outline-none focus-visible:ring-2 focus-visible:ring-white/40"
              aria-label="Следующая работа"
              @click="showNext"
            >
              →
            </button>
          </div>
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
