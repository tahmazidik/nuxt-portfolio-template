<script setup lang="ts">
import { nextTick, onBeforeUnmount, onMounted } from 'vue'

let revealObserver: IntersectionObserver | null = null
let contentObserver: MutationObserver | null = null

function observeRevealElements(root: ParentNode = document) {
  if (!revealObserver) {
    return
  }

  root.querySelectorAll<HTMLElement>('.scroll-reveal:not([data-reveal-ready])').forEach((element) => {
    element.dataset.revealReady = 'true'
    revealObserver?.observe(element)
  })
}

onMounted(async () => {
  await nextTick()

  revealObserver = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (!entry.isIntersecting) {
          return
        }

        entry.target.classList.add('is-visible')
        revealObserver?.unobserve(entry.target)
      })
    },
    { rootMargin: '0px 0px -10% 0px', threshold: 0.08 }
  )

  observeRevealElements()

  contentObserver = new MutationObserver(() => observeRevealElements())
  contentObserver.observe(document.body, { childList: true, subtree: true })
})

onBeforeUnmount(() => {
  revealObserver?.disconnect()
  contentObserver?.disconnect()
})
</script>
<template>
  <div class="overflow-x-hidden">
      <NuxtPage/>
  </div>
</template>
