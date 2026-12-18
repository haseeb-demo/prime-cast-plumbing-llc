<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

useSeoMeta({
  title: `${b.value?.title || 'Plumbing Services'} | Plumber`,
  description: `Professional plumbing and repair services. Contact ${b.value?.title || 'us'} for reliable assistance with your plumbing needs.`,
  ogTitle: `${b.value?.title || 'Plumbing Services'} | Plumber`,
  ogDescription: `Professional plumbing and repair services. Contact ${b.value?.title || 'us'} for reliable assistance with your plumbing needs.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Plumbing Services'} | Plumber`,
  twitterDescription: `Professional plumbing and repair services. Contact ${b.value?.title || 'us'} for reliable assistance with your plumbing needs.`
})

// Standard landscape OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const isMobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const submissionStatus = ref<'idle' | 'success'>('idle')

const submitForm = () => {
  if (contactForm.value.website) return // Honeypot
  
  const mailtoLink = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent('Enquiry from ' + contactForm.value.name + ' via the website')}&body=${encodeURIComponent('Name: ' + contactForm.value.name + '\nEmail: ' + contactForm.value.email + '\nPhone: ' + contactForm.value.phone + '\n\nMessage:\n' + contactForm.value.message)}`
  
  window.location.href = mailtoLink
  submissionStatus.value = 'success'
}

const safeArray = (value: any) => Array.isArray(value) ? value : []
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #075985;">
    <header class="sticky top-0 z-50 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#main" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl tracking-tight">{{ b?.title || 'Prime Cast Plumbing' }}</div>
        
        <div class="hidden md:flex gap-8 items-center">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-full text-sm font-medium hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden border-t border-gray-100 p-4 space-y-4">
        <a href="#about" class="block py-2" @click="isMobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2" @click="isMobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" class="block py-2" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32">
        <div class="grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-5xl lg:text-6xl font-extrabold tracking-tight mb-6">Expert Plumbing Services You Can Count On</h1>
            <p class="text-xl text-gray-600 mb-8 max-w-lg">Serving our community with professional plumbing repairs and maintenance. We are committed to getting your home's systems running smoothly again.</p>
            <div class="flex gap-4">
              <a :href="`tel:${b?.phone}`" class="bg-(--brand) text-white px-8 py-4 rounded-lg font-bold hover:bg-(--brand-dark)">Call (504) 458-7627</a>
              <a href="#contact" class="border border-gray-200 px-8 py-4 rounded-lg font-bold hover:bg-gray-50">Send Enquiry</a>
            </div>
          </div>
          <div class="relative h-96 lg:h-[500px]">
             <img src="https://images.unsplash.com/photo-1585704032915-c3400ca199e7?q=80&w=2000" alt="Professional plumbing services" class="rounded-2xl size-full object-cover" />
          </div>
        </div>
      </section>

      <section id="about" class="bg-gray-50 py-20">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl font-bold mb-8">About Prime Cast Plumbing</h2>
          <p class="text-lg text-gray-700 mb-6">We provide dedicated plumbing repair services for residential properties. Our team is focused on diagnosing issues correctly and offering clear, professional solutions to restore your home's functionality.</p>
          <p class="text-lg text-gray-700">Whether you are dealing with minor repairs or need expert advice on your home's plumbing systems, we are here to help. We prioritize professionalism and clear communication with every customer we serve.</p>
        </div>
      </section>

      <section id="services" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20">
        <h2 class="text-3xl font-bold mb-12 text-center">Our Services</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div class="p-8 border border-gray-100 rounded-2xl hover:shadow-lg transition">
            <UIcon name="i-lucide-wrench" class="size-10 text-(--brand) mb-6" />
            <h3 class="text-xl font-bold mb-4">Repair Services</h3>
            <p class="text-gray-600">Professional diagnosis and repair for various household plumbing issues. We work to restore your systems efficiently.</p>
          </div>
        </div>
      </section>

      <section id="reviews" class="bg-white py-20">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Customer Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 6)" :key="review.review_id" class="p-6 border rounded-xl">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold">{{ review.Name }}</p>
                  <p class="text-sm text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <p class="text-gray-700 line-clamp-4">{{ review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-4 py-20">
        <div class="grid lg:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="text-lg text-gray-600 mb-8">Need plumbing assistance? Get in touch with us using the form. Our team will review your request and get back to you.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-4">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <span>{{ b?.phone || '(504) 458-7627' }}</span>
              </div>
            </div>
          </div>
          <div class="bg-gray-50 p-8 rounded-2xl">
            <form @submit.prevent="submitForm" v-if="submissionStatus === 'idle'" class="space-y-4">
              <input type="hidden" name="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" aria-hidden="true" />
              <div>
                <label class="block text-sm font-medium mb-1">Name</label>
                <input v-model="contactForm.name" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Email</label>
                <input v-model="contactForm.email" type="email" required class="w-full p-3 border rounded-lg" />
              </div>
              <div>
                <label class="block text-sm font-medium mb-1">Message</label>
                <textarea v-model="contactForm.message" required class="w-full p-3 border rounded-lg" rows="4"></textarea>
              </div>
              <button type="submit" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold">Send Enquiry</button>
              <p class="text-xs text-gray-500 mt-4">This form opens your email app with your message ready to send.</p>
            </form>
            <div v-else class="text-center py-10">
              <p class="font-bold text-lg mb-2">Message Prepared</p>
              <p>Your email app should have opened. If it did not, please contact us directly.</p>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-gray-100 py-12">
      <div class="max-w-7xl mx-auto px-4 text-center text-gray-500 text-sm">
        <p class="font-bold text-gray-900 mb-2">{{ b?.title || 'Prime Cast Plumbing, LLC' }}</p>
        <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-lg font-bold">Call Now</a>
      <a href="#contact" class="flex-1 border border-(--brand) text-(--brand) text-center py-3 rounded-lg font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
