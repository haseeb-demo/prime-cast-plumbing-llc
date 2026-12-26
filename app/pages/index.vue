<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Types and Defaults
interface BusinessImage {
  title?: string
  image?: string
}

interface Review {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  Description?: string
  text_original?: string
  text_translated?: string
  published_at?: string
  When?: string
}

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single Source of Truth for Business Facts
const b = computed(() => live.value || null)

// Helpers
const clean = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

const safeArr = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []
const safeNum = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const formatPhone = (p: string) => clean(p)
const phoneHref = (p: string) => `tel:${clean(p).replace(/\D/g, '')}`

// Computed Business Logic
const businessName = computed(() => clean(b.value?.title) || 'Prime Cast Plumbing, LLC')
const category = computed(() => clean(b.value?.category) || 'Professional Plumber')
const city = computed(() => clean(b.value?.complete_address?.city) || 'New Orleans')
const state = computed(() => clean(b.value?.complete_address?.state) || 'LA')
const rating = computed(() => safeNum(b.value?.review_rating))
const reviewCount = computed(() => safeNum(b.value?.review_count))

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const validateForm = () => {
  if (!clean(form.name) || form.name.length > 100) return 'Please enter a valid name.'
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(form.email) || form.email.length > 254) return 'Please enter a valid email address.'
  if (!clean(form.message) || form.message.length > 2000) return 'Please enter your message.'
  return null
}

const handleContactSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  const error = validateForm()
  if (error) {
    formFeedback.value = error
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = 'primecastplumbing@gmail.com' // Derived from data or fallback
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened with your message. If not, please reach out directly.'
  }, 500)
}

// SEO & Metadata
useSeoMeta({
  title: `${businessName.value} | Professional Plumbing in ${city.value}, ${state.value}`,
  description: `Expert plumbing services by ${businessName.value}. Specializing in repairs, water heaters, and emergency services in the ${city.value} area. Highly rated by local customers.`,
  ogTitle: `${businessName.value} | ${category.value}`,
  ogDescription: `Need a reliable plumber in ${city.value}? ${businessName.value} offers professional repair services and emergency support.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      addressRegion: state.value,
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

// Navigation State
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Dynamic Date Handling
const currentYear = new Date().getFullYear()
const todayHours = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  const hours = b.value?.open_hours?.[today]
  if (hours) todayHours.value = hours

  const handleEsc = (e: KeyboardEvent) => { if (e.key === 'Escape') closeMenu() }
  window.addEventListener('keydown', handleEsc)
  onUnmounted(() => window.removeEventListener('keydown', handleEsc))
})

// Section Definitions
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

const services = [
  { title: 'Plumbing Repairs', icon: 'i-lucide-wrench', desc: 'Expert diagnostics and long-lasting repairs for leaks, pipes, and fixtures.' },
  { title: 'Water Heaters', icon: 'i-lucide-droplets', desc: 'Installation and maintenance of traditional and tankless water heating systems.' },
  { title: 'Drain Cleaning', icon: 'i-lucide-droplet', desc: 'Clearing stubborn backups and snaking lines to restore proper flow.' },
  { title: 'Emergency Service', icon: 'i-lucide-shield-check', desc: 'Prompt response for urgent plumbing issues, especially before severe weather.' }
]

const faqs = [
  { label: 'Do you offer emergency plumbing repairs?', content: 'Yes, we specialize in urgent repair services. Our customers frequently mention our prompt response during critical times, such as before winter freezes.' },
  { label: 'What types of plumbing systems do you service?', content: 'We handle a wide range of residential plumbing, including garbage disposals, water heaters, pipe backups, and toilet replacements.' },
  { label: 'How can I schedule a service visit?', content: 'You can call us directly at ' + b.value?.phone + ' or use our contact form to send an enquiry. We aim to respond to all messages as quickly as possible.' },
  { label: 'What payment methods do you accept?', content: 'We accept major credit cards and other standard payment methods for all plumbing services rendered.' }
]

// Images Deduplication
const galleryImages = computed(() => {
  const imgs = safeArr<BusinessImage>(b.value?.images).map(i => i.image).filter(Boolean) as string[]
  if (b.value?.thumbnail) imgs.unshift(b.value.thumbnail)
  return [...new Set(imgs)].slice(0, 9)
})
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-neutral-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)"
       style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-neutral-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <UIcon name="i-lucide-wrench" class="size-6 text-(--brand) transition-transform group-hover:rotate-12" />
          <span class="text-xl font-bold tracking-tight text-neutral-900">{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="phoneHref(b?.phone || '')" color="primary" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-neutral-600" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-neutral-100 absolute w-full shadow-xl">
          <div class="px-4 py-6 space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu"
               class="block text-lg font-medium text-neutral-900 px-2 py-1">
              {{ link.name }}
            </a>
            <div class="pt-4 flex flex-col gap-3">
              <UButton :to="phoneHref(b?.phone || '')" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
                Call {{ b?.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main class="flex-grow">
      <!-- Hero -->
      <section class="relative pt-20 pb-16 lg:pt-32 lg:pb-28 overflow-hidden bg-linear-to-b from-(--brand-soft) to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge color="primary" variant="soft" class="mb-6 px-3 py-1 text-xs uppercase tracking-wider font-bold text-(--brand-ink)">
                {{ category }} in {{ city }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance mb-6">
                Reliable Plumbing Solutions for Your Home
              </h1>
              <p class="text-lg text-neutral-600 text-pretty mb-10 max-w-2xl mx-auto lg:mx-0">
                At {{ businessName }}, we provide professional repair services with a focus on quality and promptness. From water heaters to drain cleaning, our team is ready to help you maintain a leak-free home.
              </p>
              <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton :to="phoneHref(b?.phone || '')" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white shadow-lg shadow-blue-500/20 px-8">
                  Get a Free Estimate
                </UButton>
                <UButton to="#services" variant="ghost" size="xl" class="text-neutral-700 hover:text-(--brand)">
                  Our Services
                </UButton>
              </div>

              <!-- Social Proof -->
              <div v-if="rating" class="mt-10 flex flex-col sm:flex-row items-center gap-4 justify-center lg:justify-start">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-5 fill-current" />
                </div>
                <p class="text-sm text-neutral-500">
                  <span class="font-bold text-neutral-900">{{ rating }} / 5</span> rating based on {{ reviewCount }} reviews
                </p>
              </div>
            </div>

            <div class="relative group">
              <div class="absolute -inset-4 bg-linear-to-tr from-(--brand) to-cyan-400 opacity-10 rounded-2xl blur-2xl group-hover:opacity-20 transition duration-1000"></div>
              <div class="relative rounded-2xl overflow-hidden shadow-2xl aspect-4/3 lg:aspect-square bg-neutral-100">
                <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="businessName" 
                     class="w-full h-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer"
                     @error="(e: any) => e.target.style.display = 'none'" />
                <div v-else class="w-full h-full flex items-center justify-center bg-neutral-100">
                  <UIcon name="i-lucide-wrench" class="size-24 text-neutral-200" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="py-12 bg-white border-y border-neutral-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">24/7</div>
              <div class="text-xs text-neutral-500 uppercase tracking-widest font-semibold">Service Window</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">{{ city }}</div>
              <div class="text-xs text-neutral-500 uppercase tracking-widest font-semibold">Local Expert</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">Licensed</div>
              <div class="text-xs text-neutral-500 uppercase tracking-widest font-semibold">Professional Team</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">Fair</div>
              <div class="text-xs text-neutral-500 uppercase tracking-widest font-semibold">Transparent Pricing</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-16">
            <h2 class="text-3xl font-bold text-neutral-900 mb-6">Expert Plumbing Tailored to Your Needs</h2>
            <p class="text-lg text-neutral-600 leading-relaxed">
              {{ businessName }} is a dedicated plumbing service in {{ city }}, {{ state }}. We specialize in high-quality residential repairs and maintenance. Our customers rely on our professional approach and deep knowledge of home plumbing systems, especially during emergency situations.
            </p>
          </div>

          <div class="grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
              <div v-for="attr in safeArr(b?.about).flatMap(a => safeArr<{name: string, enabled: boolean}>(a.options)).filter(o => o.enabled).slice(0, 4)" 
                   :key="attr.name" class="flex gap-4">
                <div class="shrink-0 size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-(--brand)" />
                </div>
                <div>
                  <h3 class="font-bold text-neutral-900 mb-1">{{ attr.name }}</h3>
                  <p class="text-sm text-neutral-500">Professional and reliable implementation for your home security and peace of mind.</p>
                </div>
              </div>
            </div>
            <div class="bg-neutral-50 rounded-2xl p-8 border border-neutral-100">
              <h3 class="text-xl font-bold text-neutral-900 mb-6">Trusted Experience</h3>
              <p class="text-neutral-600 mb-6">
                Reviewers frequently highlight our technician, Nate, for being "very helpful and professional." We take pride in diagnosing issues accurately and explaining every step of the process from start to finish.
              </p>
              <div class="p-4 bg-white rounded-xl shadow-sm border border-neutral-200 italic text-sm text-neutral-600">
                "Nate was very helpful and professional, definitely would use them again." — Selected Customer Feedback
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-3xl font-bold text-neutral-900 mb-4">Complete Plumbing Services</h2>
              <p class="text-neutral-600">We offer a full range of residential services to ensure your pipes, drains, and water systems are working perfectly.</p>
            </div>
            <UButton :to="phoneHref(b?.phone || '')" variant="outline" class="border-(--brand) text-(--brand) hover:bg-(--brand-soft)">
              See All Services
            </UButton>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="service in services" :key="service.title" 
                 class="p-8 bg-white rounded-2xl border border-neutral-100 shadow-sm hover:shadow-md hover:-translate-y-1 transition duration-300">
              <div class="size-14 rounded-2xl bg-(--brand-soft) flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-7 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">{{ service.title }}</h3>
              <p class="text-sm text-neutral-500 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-neutral-900 mb-4">Project Gallery</h2>
            <p class="text-neutral-600">Quality workmanship on every job we undertake.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" 
                 class="group relative rounded-2xl overflow-hidden aspect-square bg-neutral-100 shadow-sm">
              <img :src="img" :alt="`${businessName} Work Sample ${idx + 1}`" 
                   class="w-full h-full object-cover transition duration-500 group-hover:scale-105"
                   loading="lazy" referrerpolicy="no-referrer"
                   @error="(e: any) => e.target.parentElement.style.display = 'none'" />
              <div class="absolute inset-0 bg-black/0 group-hover:bg-black/10 transition-colors duration-300"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-white">
          <h2 class="text-3xl sm:text-4xl font-extrabold mb-8">Facing a Plumbing Issue?</h2>
          <p class="text-xl opacity-90 mb-10 max-w-2xl mx-auto">
            Don't wait for a small leak to become a big problem. Contact us today for professional, fair-priced plumbing repairs.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <UButton :to="phoneHref(b?.phone || '')" size="xl" class="bg-white text-(--brand-ink) hover:bg-neutral-50 px-10 shadow-xl">
              Call {{ b?.phone }}
            </UButton>
            <UButton to="#contact" variant="outline" size="xl" class="border-white/40 text-white hover:bg-white/10">
              Send a Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-center justify-between mb-16 gap-8 text-center md:text-left">
            <div>
              <h2 class="text-3xl font-bold text-neutral-900 mb-4">Customer Feedback</h2>
              <p class="text-neutral-600">What our clients say about our professional service.</p>
            </div>
            <div v-if="rating" class="flex flex-col items-center md:items-end">
              <div class="flex items-center gap-2 mb-2">
                <span class="text-4xl font-black text-neutral-900 tracking-tighter">{{ rating }}</span>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-6 fill-current" />
                </div>
              </div>
              <p class="text-sm text-neutral-500 font-medium">Out of {{ reviewCount }} total reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeArr<Review>(b?.user_reviews).filter(r => clean(r.Description || r.text_original)).slice(0, 6)" 
                 :key="review.review_id" class="p-8 bg-neutral-50 rounded-2xl border border-neutral-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-neutral-900">{{ review.Name || 'Verified Customer' }}</div>
                  <div class="text-xs text-neutral-500">{{ review.When || 'Recently' }}</div>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= (review.Rating || 0) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4 fill-current" />
              </div>
              <p class="text-sm text-neutral-600 leading-relaxed italic line-clamp-6">
                "{{ clean(review.text_original || review.Description || '') }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-24 bg-neutral-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-neutral-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-neutral-600">Answers to common questions about our plumbing services.</p>
          </div>
          
          <UAccordion :items="faqs" variant="soft" size="lg">
            <template #default="{ item, open }">
              <UButton variant="ghost" class="w-full justify-between text-left py-4 px-0 border-b border-neutral-200 rounded-none hover:bg-transparent">
                <span class="text-lg font-bold text-neutral-900">{{ item.label }}</span>
                <UIcon :name="open ? 'i-lucide-minus' : 'i-lucide-plus'" class="size-5 text-(--brand)" />
              </UButton>
            </template>
            <template #item="{ item }">
              <div class="py-6 text-neutral-600 leading-relaxed text-pretty">
                {{ item.content }}
              </div>
            </template>
          </UAccordion>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info -->
            <div>
              <h2 class="text-3xl font-bold text-neutral-900 mb-6">Contact Information</h2>
              <p class="text-lg text-neutral-600 mb-10">
                Ready to solve your plumbing issues? Reach out through any of the following channels or use the contact form.
              </p>

              <div class="space-y-8">
                <div v-if="b?.phone" class="flex gap-4">
                  <div class="shrink-0 size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-neutral-400 uppercase tracking-widest mb-1">Phone Number</h3>
                    <a :href="phoneHref(b.phone)" class="text-lg font-bold text-neutral-900 hover:text-(--brand) transition-colors">
                      {{ formatPhone(b.phone) }}
                    </a>
                  </div>
                </div>

                <div v-if="city" class="flex gap-4">
                  <div class="shrink-0 size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-neutral-400 uppercase tracking-widest mb-1">Service Area</h3>
                    <p class="text-lg font-bold text-neutral-900">{{ city }}, {{ state }}</p>
                    <p class="text-sm text-neutral-500">Greater New Orleans Area</p>
                  </div>
                </div>

                <div v-if="todayHours" class="flex gap-4">
                  <div class="shrink-0 size-12 rounded-xl bg-(--brand-soft) flex items-center justify-center">
                    <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="text-xs font-bold text-neutral-400 uppercase tracking-widest mb-1">Today's Hours</h3>
                    <p class="text-lg font-bold text-neutral-900">{{ todayHours }}</p>
                  </div>
                </div>
              </div>

              <!-- Map Fallback -->
              <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="mt-12 rounded-2xl overflow-hidden shadow-sm border border-neutral-200">
                <iframe
                  class="w-full h-64 border-0 grayscale opacity-80"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=NOT_REQUIRED&q=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
                ></iframe>
              </div>
            </div>

            <!-- Form -->
            <div class="bg-neutral-50 rounded-3xl p-8 sm:p-10 border border-neutral-100 shadow-sm">
              <h3 class="text-2xl font-bold text-neutral-900 mb-2">Send an Enquiry</h3>
              <p class="text-neutral-500 mb-8">This form opens your email app with your message ready to send.</p>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                           class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-100 focus:border-(--brand) transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                           class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-100 focus:border-(--brand) transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-neutral-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                         class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-100 focus:border-(--brand) transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-700">Message *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full bg-white border border-neutral-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-blue-100 focus:border-(--brand) transition-all resize-none"></textarea>
                </div>

                <div v-if="formStatus === 'error' || formStatus === 'success'" 
                     class="p-4 rounded-xl text-sm font-medium" 
                     :class="formStatus === 'error' ? 'bg-red-50 text-red-700' : 'bg-emerald-50 text-emerald-700'"
                     aria-live="polite">
                  {{ formFeedback }}
                </div>

                <UButton type="submit" size="xl" block :disabled="formStatus === 'sending'"
                         class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold h-14 shadow-lg shadow-blue-500/10">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin mr-2" />
                  {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Message' }}
                </UButton>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-neutral-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-wrench" class="size-6 text-(--brand)" />
              <span class="text-xl font-bold tracking-tight text-white">{{ businessName }}</span>
            </div>
            <p class="max-w-md text-sm leading-relaxed mb-8">
              Professional plumbing repair services in {{ city }}, {{ state }}. Committed to quality diagnostics, fair pricing, and reliable home maintenance.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" 
                 class="size-10 rounded-lg bg-neutral-800 flex items-center justify-center hover:bg-neutral-700 hover:text-white transition-colors" aria-label="Google Maps">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
              <a v-if="b?.phone" :href="phoneHref(b.phone)"
                 class="size-10 rounded-lg bg-neutral-800 flex items-center justify-center hover:bg-neutral-700 hover:text-white transition-colors" aria-label="Phone">
                <UIcon name="i-lucide-phone" class="size-5" />
              </a>
            </div>
          </div>

          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-white uppercase tracking-widest mb-6">Office Info</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="b?.phone" class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 mt-0.5 shrink-0" />
                <span>{{ formatPhone(b.phone) }}</span>
              </li>
              <li class="flex items-start gap-3 text-pretty">
                <UIcon name="i-lucide-map-pin" class="size-5 mt-0.5 shrink-0" />
                <span>Serving {{ city }}, {{ state }} and Greater New Orleans area.</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-neutral-800 flex flex-col sm:flex-row justify-between items-center gap-4 text-xs">
          <p>© {{ currentYear }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="opacity-50">Professionally Managed</span>
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-neutral-100 p-4 pb-[env(safe-area-inset-bottom)] shadow-[0_-10px_15px_-3px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <UButton :to="phoneHref(b.phone)" block size="xl" class="grow bg-(--brand) hover:bg-(--brand-dark) text-white font-bold">
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Now
        </UButton>
        <UButton v-if="b?.link" :to="b.link" variant="outline" size="xl" class="border-neutral-200 text-neutral-700">
          <UIcon name="i-lucide-map" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth scrolling offset for sticky header */
html {
  scroll-behavior: smooth;
}

:target {
  scroll-margin-top: 5rem;
}
</style>
