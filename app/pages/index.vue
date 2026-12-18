<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Types
interface BusinessData {
  title?: string
  category?: string
  phone?: string
  review_rating?: number
  review_count?: number
  user_reviews?: any[]
  about?: any[]
}

// Data Fetching
const { data: rawData } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => rawData.value as BusinessData | null)

// Formatting Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  return value.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => cleanString(b.value?.title) || 'Plumbing Services')

// SEO & Head
useSeoMeta({
  title: `${businessName.value} | Plumber`,
  description: `Professional plumbing repair services available. Contact ${businessName.value} for expert assistance with your plumbing needs.`,
  ogTitle: `${businessName.value}`,
  ogDescription: `Professional plumbing repair services.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessName.value}`,
  twitterDescription: `Professional plumbing repair services.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// UI State
const mobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// Form Logic
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (form.value.website) return // Honeypot
  if (!form.value.name || !form.value.email || !form.value.message) {
    status.value = 'error'
    return
  }
  
  const body = `Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone || 'N/A'}\n\nMessage:\n${form.value.message}`
  const mailto = `mailto:${b.value?.phone ? '' : 'plumbing@example.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(body)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-stone-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-stone-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight">{{ businessName }}</a>
        
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <UButton :label="b?.phone ? 'Call Now' : 'Contact'" :to="b?.phone ? `tel:${b.phone}` : '#contact'" />
        </div>

        <button class="md:hidden" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav -->
      <div v-if="mobileMenuOpen" class="md:hidden border-t p-6 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="mobileMenuOpen = false">{{ link.name }}</a>
      </div>
    </header>

    <main>
      <!-- Hero -->
      <section id="hero" class="py-20 md:py-32 px-6 bg-(--brand-soft)">
        <div class="max-w-3xl mx-auto text-center space-y-6">
          <UBadge color="neutral" variant="subtle" size="lg">Expert Plumbing Services</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold tracking-tighter text-balance">
            Reliable Plumbing Solutions You Can Trust
          </h1>
          <p class="text-xl text-stone-600 text-balance">
            Professional plumbing repair services for your home. We are dedicated to quality workmanship and getting your systems back in order quickly.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center pt-4">
            <UButton size="xl" label="Get Help Now" to="#contact" />
            <UButton size="xl" variant="outline" label="Our Services" to="#services" />
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 max-w-5xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-8">About Our Plumbing Services</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-4 text-lg text-stone-600">
            <p>At {{ businessName }}, we specialize in essential plumbing repair services to keep your household running smoothly. We understand how disruptive plumbing issues can be, and we aim to provide straightforward, effective fixes for our customers.</p>
            <p>Whether you're dealing with standard repairs or unexpected maintenance, our focus remains on diagnostics and resolving the core issue efficiently. We value clear communication and aim to leave your home in good working order.</p>
          </div>
          <div class="bg-stone-100 rounded-2xl p-8 aspect-square flex items-center justify-center">
            <UIcon name="i-lucide-wrench" class="size-24 text-(--brand)" />
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-stone-50 px-6">
        <div class="max-w-5xl mx-auto">
          <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
          <div v-if="b?.user_reviews?.length" class="grid md:grid-cols-2 gap-6">
            <div v-for="review in b.user_reviews.slice(0, 4)" :key="review.review_id" class="bg-white p-6 rounded-xl border border-stone-100 shadow-sm">
              <div class="flex items-center gap-2 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <p class="text-sm text-stone-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-stone-700 italic line-clamp-4">"{{ review.Description }}"</p>
            </div>
          </div>
          <p v-else class="text-stone-500 italic">No reviews currently available.</p>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-6 max-w-5xl mx-auto">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="text-lg text-stone-600 mb-8">Ready to get your plumbing fixed? Reach out to us via phone or use the form below to outline your needs, and we will get back to you shortly.</p>
            
            <div class="space-y-4">
              <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-3 text-(--brand-ink) hover:underline font-medium">
                <UIcon name="i-lucide-phone" /> {{ b.phone }}
              </a>
            </div>
          </div>

          <form @submit.prevent="handleSubmit" class="space-y-4 bg-stone-50 p-8 rounded-xl border border-stone-100">
            <input type="text" name="website" class="hidden" v-model="form.website" tabindex="-1" aria-hidden="true" />
            
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md h-32"></textarea>
            </div>
            <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-3 rounded-md font-bold hover:bg-(--brand-dark)">
              Send Enquiry
            </button>
            <p class="text-xs text-stone-500">This form opens your email app with your message ready to send.</p>
            <div v-if="status === 'success'" class="text-green-600 font-medium">Your email app should have opened!</div>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-950 text-stone-400 py-12 px-6 text-center">
      <p class="font-bold text-white mb-2">{{ businessName }}</p>
      <p class="text-sm">Professional plumbing repair services dedicated to keeping your home systems running efficiently.</p>
      <p class="text-xs mt-8">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <UButton label="Call" :to="b?.phone ? `tel:${b.phone}` : '#contact'" class="flex-1 justify-center" />
      <UButton label="Message" to="#contact" variant="outline" class="flex-1 justify-center" />
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
