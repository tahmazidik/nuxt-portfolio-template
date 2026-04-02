<script setup lang="ts">
import HeroSection from "~/widgets/hero/ui/HeroSection.vue";
import StorySection from "~/widgets/story/ui/StorySection.vue";
import GallerySection from "~/widgets/gallery/ui/Gallerysection.vue";
import StatsSection from "~/widgets/stats/ui/StatsSection.vue";
import InterviewSection from "~/widgets/interview/ui/InterviewSection.vue";
import ArticleSection from "~/widgets/articles/ui/ArticleSection.vue"
import ContactSection from "~/widgets/contact/ui/ContactSection.vue"

useSeoMeta({
  title: 'Valeria Art Studio',
  description: 'Editorial-style portfolio website for Valeria with a gallery, story, articles, and contact section.',
  ogTitle: 'Valeria Art Studio',
  ogDescription: 'Original visual work, curated gallery, and contact details in a polished Nuxt portfolio.',
})
</script>

<template>
  <main>
    <HeroSection />
    <StorySection />
    <GallerySection />
    <StatsSection />
    <InterviewSection />
    <ArticleSection />
    <ContactSection />
  </main>
</template>

<style scoped lang="scss">
</style>
