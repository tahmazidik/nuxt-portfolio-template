<script setup lang="ts">
import Container from '~/shared/ui/Container.vue';

const heroVariant: 'signature' | 'editorial' = 'signature';
const isEditorial = heroVariant === 'editorial';
</script>

<template>
  <header class="bg-white">
    <Container>
      <div class="py-4 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-full border border-black flex items-center justify-center text-xs font-semibold">
            VA
          </div>
          <span class="font-semibold tracking-[0.35em] uppercase text-xs">
            Valeria Art Studio
          </span>
        </div>

        <nav class="flex items-center gap-6 text-[11px] uppercase">
          <a href="#" class="border-b border-black pb-1">
            Home
          </a>
          <a href="#about" class="text-gray-500 hover:text-black transition">
            About
          </a>
          <a href="#gallery" class="text-gray-500 hover:text-black transition">
            Gallery
          </a>
          <a href="#interview" class="text-gray-500 hover:text-black transition">
            Interview
          </a>
          <a href="#articles" class="text-gray-500 hover:text-black transition">
            Articles
          </a>
          <a href="#contact" class="text-gray-500 hover:text-black transition">
            Contact
          </a>
        </nav>

        <div class="flex items-center gap-3 text-[11px] uppercase text-gray-500">
          <span class="tracking-[0.25em]">Follow</span>
          <a href="#" class="hover:text-black transition" aria-label="Instagram">Ig</a>
          <a href="#" class="hover:text-black transition" aria-label="Behance">Be</a>
          <a href="#" class="hover:text-black transition" aria-label="Pinterest">Pn</a>
        </div>
      </div>
    </Container>
  </header>
  <section class="relative isolate overflow-hidden bg-black text-white min-h-[620px] h-[78svh] md:h-[86svh] max-h-[920px]">
    <picture class="absolute inset-0">
      <source :srcset="isEditorial ? '/images/test2.jpg' : '/images/test3.jpg'" media="(max-width: 767px)" />
      <img
        :src="isEditorial ? '/images/test1.jpg' : '/images/test5.jpg'"
        alt="Portrait and artwork by Valeria"
        :class="[
          'h-full w-full object-cover object-center',
          isEditorial ? 'md:object-[50%_30%]' : 'md:object-[50%_33%]'
        ]"
      />
    </picture>

    <div class="absolute inset-0 bg-gradient-to-r from-black/75 via-black/45 to-black/20" />
    <div class="absolute inset-0 bg-gradient-to-t from-black/35 via-transparent to-transparent" />

    <div class="absolute inset-0 z-10">
      <Container>
        <div class="flex h-full items-end justify-end pb-12 md:items-center md:pb-0">
          <div class="p-4 md:p-6 max-w-xl text-right space-y-4 md:space-y-5">
            <h1 class="text-4xl sm:text-5xl md:text-6xl font-semibold leading-tight">
              {{ isEditorial ? 'Paintings With A Quiet Pulse.' : 'Valeria Creates Art That Stays With You.' }}
            </h1>

            <p class="text-sm md:text-base text-white/90 leading-relaxed">
              {{
                isEditorial
                  ? 'A curated collection of canvas works where color, texture, and mood meet in a single frame.'
                  : 'Original paintings, delicate color stories, and expressive details that turn emotion into visual form.'
              }}
            </p>

            <div>
              <a
                href="#gallery"
                class="inline-flex items-center justify-center px-7 py-3 border border-white text-xs tracking-[0.25em] uppercase hover:bg-white hover:text-black transition"
              >
                View gallery
                <span class="ml-2 text-[20px]">→</span>
              </a>
            </div>
          </div>
        </div>
      </Container>

      <div class="absolute bottom-6 left-6 text-white/10 text-5xl md:text-8xl font-bold tracking-[0.25em] uppercase pointer-events-none select-none">
        {{ isEditorial ? 'Fine Collection' : 'Original Art' }}
      </div>
    </div>
  </section>
</template>