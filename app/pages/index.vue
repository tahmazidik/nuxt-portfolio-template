<script setup lang="ts">
import HeroSection from "~/widgets/hero/ui/HeroSection.vue";
import StorySection from "~/widgets/story/ui/StorySection.vue";
import GallerySection from "~/widgets/gallery/ui/Gallerysection.vue";
import StatsSection from "~/widgets/stats/ui/StatsSection.vue";
import InterviewSection from "~/widgets/interview/ui/InterviewSection.vue";
import ArticleSection from "~/widgets/articles/ui/ArticleSection.vue"
import ContactSection from "~/widgets/contact/ui/ContactSection.vue"

useSeoMeta({
  title: 'Valeria, Selected Works',
  description: 'Цифровая галерея Валерии: живопись, свет, фактура и серия избранных работ в выставочной подаче.',
  ogTitle: 'Valeria, Selected Works',
  ogDescription: 'Поэтичная цифровая галерея с избранными работами, художественным манифестом и личным контактом.',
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
