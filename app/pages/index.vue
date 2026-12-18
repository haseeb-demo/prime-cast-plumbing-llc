<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value)

definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: `${b.value?.title || 'Plumbing Services'} | Plumber`,
  description: `Professional plumbing repair services. Contact ${b.value?.title || 'us'} for reliable plumbing assistance.`,
  ogTitle: `${b.value?.title || 'Plumbing Services'} | Plumber`,
  ogDescription: `Professional plumbing repair services. Contact ${b.value?.title || 'us'} for reliable plumbing assistance.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Plumbing Services'} | Plumber`,
  twitterDescription: `Professional plumbing repair services. Contact ${b.value?.title || 'us'} for reliable plumbing assistance.`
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

const isMenuOpen = ref(false)

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => cleanString(b.value?.title) || 'Plumbing Services')
const phone = computed(() => cleanString(b.value?.phone))

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => cleanString(r.Description))
})

const avgRating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)
</script>

<template>
  <div class="bg-white text-gray-900 font-sans antialiased [--brand:#0056b3] [--brand-dark:#004494] [--brand-soft:#eef6ff] [--brand-ink:#003d80]">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-gray-100">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="font-bold text-xl tracking-tight text-(--brand-ink)">{{ businessName }}</div>
        
        <div class="hidden md:flex gap-8 items-center text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
          <UButton v-if="phone" :to="`tel:${phone}`" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">
            Call Now: {{ phone }}
          </UButton>
        </div>

        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t bg-white p-4 flex flex-col gap-4">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="skip" class="min-h-dvh">
      <!-- Hero -->
      <section class="py-20 md:py-32 bg-(--brand-soft)">
        <div class="container mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl md:text-6xl font-extrabold text-(--brand-ink) mb-6 leading-tight text-balance">
              Professional Plumbing Repairs You Can Trust
            </h1>
            <p class="text-lg text-gray-700 mb-8 max-w-lg">
              Providing reliable repair services for your home. Experienced support when you need it most.
            </p>
            <div class="flex gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">
                Call {{ phone }}
              </UButton>
            </div>
            <div v-if="reviewCount > 0" class="mt-8 flex items-center gap-2 text-sm text-gray-600">
              <div class="flex text-amber-500">
                <UIcon name="i-lucide-star" v-for="i in 5" :key="i" class="size-4" />
              </div>
              <span>{{ avgRating }} stars from {{ reviewCount }} reviews</span>
            </div>
          </div>
          <div class="relative rounded-2xl overflow-hidden shadow-2xl h-80 md:h-96">
            <img 
              :src="b?.thumbnail || 'https://images.unsplash.com/photo-1585704032915-c3400ca199e8?q=80&w=800&auto=format'" 
              alt="Plumbing services" 
              class="w-full h-full object-cover"
              loading="eager"
            />
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Our Services</h2>
        <div class="prose max-w-3xl">
          <p class="text-lg text-gray-600">
            {{ businessName }} specializes in professional plumbing repair services. 
            We are dedicated to providing efficient solutions to common household plumbing issues, 
            helping homeowners maintain their properties.
          </p>
          <p class="text-lg text-gray-600">
            Whether you are dealing with persistent leaks, drainage concerns, or general repair needs, 
            our goal is to provide clear communication and reliable workmanship for your plumbing requirements.
          </p>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-xl shadow-sm border border-gray-100">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" class="size-10" />
                <div>
                  <div class="font-semibold text-sm">{{ review.Name }}</div>
                  <div class="text-xs text-gray-500">{{ review.When }}</div>
                </div>
              </div>
              <p class="text-gray-700 text-sm line-clamp-4">{{ review.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 container mx-auto px-4">
        <div class="grid md:grid-cols-2 gap-16">
          <div>
            <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
            <p class="text-gray-600 mb-8">Have a question or need plumbing assistance? Reach out to us directly.</p>
            <div class="space-y-4">
              <div class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="text-(--brand)" />
                <a :href="`tel:${phone}`" class="hover:text-(--brand)">{{ phone }}</a>
              </div>
            </div>
          </div>
          <form @submit.prevent class="bg-white p-8 rounded-2xl border border-gray-100 shadow-lg">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input type="text" required class="w-full p-3 rounded-md border border-gray-300" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" required class="w-full p-3 rounded-md border border-gray-300" />
            </div>
            <div class="mb-6">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea required class="w-full p-3 rounded-md border border-gray-300 min-h-32"></textarea>
            </div>
            <UButton size="lg" class="w-full bg-(--brand) hover:bg-(--brand-dark) justify-center">
              Send Enquiry
            </UButton>
            <p class="text-xs text-gray-500 mt-4 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="py-12 bg-gray-900 text-white text-center">
      <div class="container mx-auto px-4">
        <div class="font-bold text-xl mb-4">{{ businessName }}</div>
        <p class="text-gray-400 text-sm max-w-sm mx-auto mb-8">
          Reliable plumbing repair services provided with professional care.
        </p>
        <div class="text-xs text-gray-600">© {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</div>
      </div>
    </footer>
  </div>
</template>

<style>
html { scroll-behavior: smooth; }
</style>
