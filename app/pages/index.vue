<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useSeoMeta({
  title: computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`),
  description: computed(() => `Visit ${b.value?.title || 'our dental surgery'} in Karachi for professional dental care. Located at ${b.value?.address || 'Karachi'}.`),
  ogTitle: computed(() => b.value?.title || 'Dental Clinic'),
  ogDescription: 'Professional dental clinic providing expert oral healthcare services in Karachi.',
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

const navOpen = ref(false)
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown) { return typeof val === 'string' ? val.trim() : '' }

function handleSubmit() {
  if (form.value.website) return
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via the website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nEmail: ' + form.value.email + '\nPhone: ' + form.value.phone + '\n\nMessage:\n' + form.value.message)}`
  window.location.href = mailto
  status.value = 'success'
}

const currentDay = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})
</script>

<template>
  <div class="min-h-screen bg-white text-stone-900 [--brand:#0ea5e9] [--brand-dark:#0284c7] [--brand-soft:#f0f9ff] [--brand-ink:#0369a1]">
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 md:px-6">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="text-lg font-bold">{{ b?.title || 'Clinic' }}</div>
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#hours" class="text-sm font-medium hover:text-(--brand)">Hours</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" variant="solid" color="sky">Call Now</UButton>
        </div>
        <button class="md:hidden" @click="navOpen = !navOpen" aria-label="Menu" :aria-expanded="navOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="navOpen" class="md:hidden p-4 border-t border-stone-100 flex flex-col gap-4">
        <a href="#about" @click="navOpen = false">About</a>
        <a href="#hours" @click="navOpen = false">Hours</a>
        <a href="#contact" @click="navOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="mx-auto max-w-7xl px-4 py-16 md:py-24 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6 text-balance">{{ b?.title }}</h1>
        <p class="text-xl text-stone-600 mb-8 max-w-2xl mx-auto">Expert dental care and oral health services in the heart of Karachi.</p>
        <div class="flex gap-4 justify-center">
          <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" size="lg">Call {{ b?.phone }}</UButton>
        </div>
      </section>

      <section id="about" class="bg-stone-50 py-16">
        <div class="mx-auto max-w-3xl px-4 text-center">
          <h2 class="text-3xl font-bold mb-6">About Our Practice</h2>
          <p class="text-lg text-stone-700 leading-relaxed">Dedicated to providing high-quality, compassionate dental care. We focus on patient comfort and effective treatment plans tailored to your individual needs.</p>
        </div>
      </section>

      <section id="hours" class="py-16">
        <div class="mx-auto max-w-4xl px-4">
          <h2 class="text-3xl font-bold mb-8 text-center">Opening Hours</h2>
          <div class="grid md:grid-cols-2 gap-4">
            <div v-for="(times, day) in b?.open_hours" :key="day" :class="['p-4 rounded-lg', day === currentDay ? 'bg-(--brand-soft) ring-1 ring-(--brand)' : 'bg-stone-100']">
              <span class="font-bold block">{{ day }}</span>
              <span v-for="time in times" :key="time" class="text-sm">{{ time }}</span>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-16 bg-stone-50">
        <div class="mx-auto max-w-5xl px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get In Touch</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="handleSubmit" class="bg-white p-6 rounded-xl border border-stone-200">
            <input type="hidden" name="website" tabindex="-1" v-model="form.website" aria-hidden="true">
            <div class="space-y-4">
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="form.name" required class="w-full p-2 border border-stone-300 rounded" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="form.email" type="email" required class="w-full p-2 border border-stone-300 rounded" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="form.message" required class="w-full p-2 border border-stone-300 rounded" rows="4"></textarea>
              </div>
              <p class="text-xs text-stone-500">This form opens your email app with your message ready to send.</p>
              <UButton type="submit" :disabled="status === 'sending'" block>Prepare Email</UButton>
              <p v-if="status === 'success'" class="text-sm text-emerald-600">Your email app should have opened.</p>
            </div>
          </form>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 py-8 text-center text-sm text-stone-500">
      &copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.
    </footer>

    <div class="fixed bottom-0 left-0 right-0 p-4 md:hidden flex gap-2 bg-white border-t border-stone-200 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" icon="i-lucide-phone" block>Call</UButton>
      <UButton :to="b?.link" variant="outline" icon="i-lucide-map-pin" block>Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
