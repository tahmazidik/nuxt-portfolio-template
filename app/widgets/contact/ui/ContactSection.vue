<script setup lang="ts">
import { computed, reactive } from 'vue'
import Container from '~/shared/ui/Container.vue'

const contactLinks = [
  {
    id: 'email',
    label: 'Email',
    value: 'hello@valeria.art',
    href: 'mailto:hello@valeria.art',
  },
  {
    id: 'instagram',
    label: 'Instagram',
    value: '@valeria.studio',
    href: 'https://instagram.com',
  },
]

const form = reactive({
  name: '',
  email: '',
  message: '',
})

const primaryContactEmail = 'hello@valeria.art'

const isFormValid = computed(() => {
  return form.name.trim() && form.email.trim() && form.message.trim()
})

function handleSubmit() {
  if (!isFormValid.value || !import.meta.client) {
    return
  }

  const subject = encodeURIComponent(`Новое сообщение от ${form.name.trim()}`)
  const body = encodeURIComponent(
    `Имя: ${form.name.trim()}\nEmail: ${form.email.trim()}\n\n${form.message.trim()}`
  )

  window.location.href = `mailto:${primaryContactEmail}?subject=${subject}&body=${body}`
}
</script>

<template>
  <section
    id="contact"
    class="bg-[radial-gradient(120%_120%_at_0%_0%,#f9f3ea_0%,#f3eadf_44%,#ede2d4_100%)] py-20 md:py-28"
  >
    <Container>
      <div class="grid gap-14 lg:grid-cols-[minmax(0,0.95fr)_minmax(0,1.05fr)] lg:gap-20">
        <div class="space-y-8">
          <div class="space-y-4">
            <p class="text-[11px] uppercase tracking-[0.35em] text-neutral-500">
              Contact
            </p>

            <h2 class="font-['Panama'] text-4xl leading-[1.02] text-neutral-900 sm:text-5xl">
              Если работа откликнулась, давай продолжим разговор.
            </h2>
          </div>

          <p class="max-w-md text-sm leading-7 text-neutral-600">
            Здесь лучше оставить не ощущение студии с офисами, а более личный
            и спокойный способ связи: для сотрудничества, покупки работ или
            обсуждения будущего проекта.
          </p>

          <div class="space-y-4 border-t border-black/10 pt-6">
            <a
              v-for="item in contactLinks"
              :key="item.id"
              :href="item.href"
              target="_blank"
              rel="noreferrer"
              class="flex items-end justify-between gap-4 border-b border-black/10 pb-3 text-sm text-neutral-700 transition hover:text-black"
            >
              <span class="uppercase tracking-[0.24em] text-neutral-400">{{ item.label }}</span>
              <span>{{ item.value }}</span>
            </a>
          </div>

          <p class="max-w-sm text-sm italic leading-7 text-neutral-500">
            Можно написать о покупке работы, персональном проекте или просто
            о том, какое чувство оставила у тебя серия.
          </p>
        </div>

        <div class="rounded-[32px] border border-white/60 bg-white/55 p-6 shadow-[0_20px_60px_rgba(76,55,32,0.08)] backdrop-blur md:p-8">
          <form class="space-y-8" @submit.prevent="handleSubmit">
            <div class="space-y-2">
              <label for="contact-name" class="text-[11px] uppercase tracking-[0.24em] text-neutral-500">
                Имя
              </label>
              <input
                id="contact-name"
                v-model="form.name"
                type="text"
                name="name"
                autocomplete="name"
                placeholder="Как к тебе обращаться"
                required
                class="w-full border-b border-neutral-300 bg-transparent py-3 text-sm text-neutral-900 placeholder:text-neutral-400 focus:border-black focus:outline-none"
              />
            </div>

            <div class="space-y-2">
              <label for="contact-email" class="text-[11px] uppercase tracking-[0.24em] text-neutral-500">
                Email
              </label>
              <input
                id="contact-email"
                v-model="form.email"
                type="email"
                name="email"
                autocomplete="email"
                placeholder="Куда можно ответить"
                required
                class="w-full border-b border-neutral-300 bg-transparent py-3 text-sm text-neutral-900 placeholder:text-neutral-400 focus:border-black focus:outline-none"
              />
            </div>

            <div class="space-y-2">
              <label for="contact-message" class="text-[11px] uppercase tracking-[0.24em] text-neutral-500">
                Сообщение
              </label>
              <textarea
                id="contact-message"
                v-model="form.message"
                name="message"
                rows="5"
                placeholder="Расскажи, что тебе откликнулось или что хочется обсудить"
                required
                class="w-full resize-none border-b border-neutral-300 bg-transparent py-3 text-sm text-neutral-900 placeholder:text-neutral-400 focus:border-black focus:outline-none"
              />
            </div>

            <div class="flex flex-col gap-4 pt-2 sm:flex-row sm:items-center sm:justify-between">
              <p class="max-w-xs text-sm leading-6 text-neutral-500">
                Форма откроет почтовое приложение с уже подготовленным письмом.
              </p>

              <button
                type="submit"
                :disabled="!isFormValid"
                class="inline-flex items-center justify-center rounded-full bg-black px-6 py-3 text-[11px] uppercase tracking-[0.26em] text-white transition hover:bg-neutral-900 disabled:cursor-not-allowed disabled:bg-neutral-300"
              >
                Отправить
              </button>
            </div>
          </form>
        </div>
      </div>
    </Container>
  </section>
</template>
