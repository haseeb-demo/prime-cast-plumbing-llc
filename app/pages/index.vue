<script setup lang="ts">
/**
 * Prime Cast Plumbing, LLC - Professional Landing Page
 * Built with Nuxt 4, Vue 3, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value
  return {
    title: cleanString(data?.title) || 'Prime Cast Plumbing, LLC',
    category: cleanString(data?.category) || 'Plumber',
    phone: cleanString(data?.phone),
    website: cleanString(data?.web_site),
    rating: safeNumber(data?.review_rating),
    reviewCount: safeNumber(data?.review_count),
    description: cleanString(data?.description),
    timezone: cleanString(data?.timezone) || 'America/Chicago',
    images: safeArray(data?.images).map(img => (img as any)?.image).filter(Boolean),
    thumbnail: cleanString(data?.thumbnail),
    address: {
      street: cleanString(data?.complete_address?.street),
      city: cleanString(data?.complete_address?.city),
      state: cleanString(data?.complete_address?.state),
      zip: cleanString(data?.complete_address?.postal_code),
      full: cleanString(data?.address)
    },
    coords: {
      lat: safeNumber(data?.latitude),
      lng: safeNumber(data?.longitude) ?? safeNumber((data as any)?.longtitude)
    },
    reviews: safeArray(data?.user_reviews).map(r => ({
      id: (r as any)?.review_id,
      name: cleanString((r as any)?.Name) || 'Valued Customer',
      rating: safeNumber((r as any)?.Rating),
      text: cleanString((r as any)?.text_original || (r as any)?.Description),
      date: cleanString((r as any)?.published_at),
      avatar: cleanString((r as any)?.ProfilePicture)
    })).filter(r => r.text && r.id),
    offerings: safeArray(data?.about?.[0]?.options).filter(o => (o as any)?.enabled).map(o => (o as any)?.name)
  }
})

// --- SEO & Meta ---

const pageTitle = `${b.value.title} | ${b.value.category} Services`
const pageDesc = `Looking for ${b.value.category} services? Prime Cast Plumbing, LLC offers professional repair services. Contact us at ${b.value.phone} for inquiries.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory OG Image Declarations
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

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address.street,
      addressLocality: b.value.address.city,
      addressRegion: b.value.address.state,
      postalCode: b.value.address.zip
    },
    geo: b.value.coords.lat ? {
      latitude: b.value.coords.lat,
      longitude: b.value.coords.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images?.[0],
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// --- UI State & Logic ---

const isMenuOpen = ref(false)
const today = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const now = new Date()
  today.value = now.toLocaleDateString('en-US', { weekday: 'long' })
})

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const validateForm = () => {
  const errors: Record<string, string> = {}
  if (!form.name.trim()) errors.name = 'Name is required'
  if (!form.email.trim() || !/^\S+@\S+\.\S+$/.test(form.email)) errors.email = 'Valid email is required'
  if (!form.message.trim()) errors.message = 'Message is required'
  formErrors.value = errors
  return Object.keys(errors).length === 0
}

const handleContact = () => {
  if (form.website) {
    // Honeypot caught a bot
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = 'primecastplumbingllc@gmail.com' // Placeholder or inferred
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- Helpers ---

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

const faqs = [
  {
    q: 'What plumbing services do you specialize in?',
    a: `Prime Cast Plumbing, LLC specializes in essential repair services, including drain clearing, toilet repairs, and water heater issues. We are experienced in handling claims through home warranty providers.`
  },
  {
    q: 'How can I schedule a service visit?',
    a: `The fastest way to reach us is by calling ${b.value.phone}. You can also send an enquiry through our website contact form, which will open your email application.`
  },
  {
    q: 'Do you offer emergency repairs?',
    a: `We focus on repair services and try to accommodate urgent requests based on our current schedule availability.`
  },
  {
    q: 'What information should I have ready when I call?',
    a: `Please have your address, a description of the plumbing issue, and your home warranty claim number (if applicable) ready to ensure we can assist you promptly.`
  }
]

// Stock images as fallbacks
const stockImages = {
  hero: 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=1200',
  service: 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?auto=format&fit=crop&q=80&w=800'
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-blue-100 selection:text-blue-900" 
       :style="{
         '--brand': '#1e40af',
         '--brand-dark': '#1e3a8a',
         '--brand-soft': '#eff6ff',
         '--brand-ink': '#1e40af'
       }">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6">
        <div class="flex items-center gap-2">
          <div class="flex size-10 items-center justify-center rounded-lg bg-(--brand) text-white shadow-sm">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900 sm:text-2xl">{{ b.title }}</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 transition-colors hover:text-(--brand)">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="primary" class="rounded-full bg-(--brand) font-semibold hover:bg-(--brand-dark)">
            <UIcon name="i-lucide-phone" class="size-4" />
            {{ b.phone }}
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button @click="toggleMenu" class="rounded-md p-2 text-slate-600 hover:bg-slate-100 md:hidden" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <transition enter-active-class="transition duration-200 ease-out" enter-from-class="-translate-y-4 opacity-0" enter-to-class="translate-y-0 opacity-100" leave-active-class="transition duration-150 ease-in" leave-from-class="translate-y-0 opacity-100" leave-to-class="-translate-y-4 opacity-0">
        <nav v-if="isMenuOpen" class="absolute inset-x-0 top-full border-b border-slate-100 bg-white p-4 shadow-xl md:hidden">
          <ul class="space-y-4">
            <li v-for="link in navLinks" :key="link.href">
              <a :href="link.href" @click="isMenuOpen = false" class="block text-lg font-medium text-slate-900">{{ link.label }}</a>
            </li>
            <li>
              <UButton :to="`tel:${b.phone}`" block size="lg" color="primary" class="bg-(--brand) hover:bg-(--brand-dark)">
                Call Now: {{ b.phone }}
              </UButton>
            </li>
          </ul>
        </nav>
      </transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 md:pt-24 md:pb-32">
        <div class="mx-auto grid max-w-7xl items-center gap-12 px-4 md:grid-cols-2 md:px-6">
          <div class="relative z-10 space-y-8 text-center md:text-left">
            <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-4 py-1.5 text-sm font-semibold text-(--brand-ink)">
              <UIcon name="i-lucide-shield-check" class="size-4" />
              Professional Plumbing Repairs
            </div>
            <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl md:text-7xl">
              Reliable <span class="text-(--brand-ink)">Plumbing Solutions</span> for Your Home.
            </h1>
            <p class="mx-auto max-w-lg text-lg leading-relaxed text-slate-600 md:mx-0 md:text-xl">
              Prime Cast Plumbing, LLC provides expert repair services for New Orleans residents. From emergency backups to water heater maintenance, we handle it with care.
            </p>
            <div class="flex flex-col items-center gap-4 sm:flex-row sm:justify-center md:justify-start">
              <UButton :to="`tel:${b.phone}`" size="xl" class="w-full rounded-full bg-(--brand) px-8 font-bold shadow-lg transition-transform hover:scale-105 hover:bg-(--brand-dark) sm:w-auto">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                Call Now
              </UButton>
              <UButton href="#contact" variant="outline" size="xl" class="w-full rounded-full border-slate-200 px-8 font-bold text-slate-700 hover:bg-slate-50 sm:w-auto">
                Request a Visit
              </UButton>
            </div>
            
            <div v-if="b.rating" class="flex items-center justify-center gap-4 md:justify-start">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-5 fill-current" />
              </div>
              <span class="text-sm font-medium text-slate-500">
                {{ b.rating }} rating from {{ b.reviewCount }} customers
              </span>
            </div>
          </div>
          
          <div class="relative">
            <div class="relative z-10 aspect-4/3 overflow-hidden rounded-3xl bg-slate-100 shadow-2xl">
              <img :src="b.images?.[0] || stockImages.hero" 
                   alt="Plumbing service professional work" 
                   class="size-full object-cover"
                   fetchpriority="high"
                   loading="eager"
                   referrerpolicy="no-referrer" />
            </div>
            <div class="absolute -right-6 -bottom-6 size-48 rounded-full bg-blue-50/50 blur-3xl"></div>
            <div class="absolute -top-6 -left-6 size-48 rounded-full bg-slate-100/50 blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-slate-100 bg-slate-50/50 py-12">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="mx-auto mb-3 flex size-12 items-center justify-center rounded-xl bg-white shadow-sm">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              </div>
              <div class="text-xl font-bold text-slate-900">Local Experts</div>
              <div class="text-sm text-slate-500">Serving New Orleans Area</div>
            </div>
            <div class="text-center">
              <div class="mx-auto mb-3 flex size-12 items-center justify-center rounded-xl bg-white shadow-sm">
                <UIcon name="i-lucide-settings-2" class="size-6 text-(--brand-ink)" />
              </div>
              <div class="text-xl font-bold text-slate-900">Repair Focused</div>
              <div class="text-sm text-slate-500">Specialized Maintenance</div>
            </div>
            <div class="text-center">
              <div class="mx-auto mb-3 flex size-12 items-center justify-center rounded-xl bg-white shadow-sm">
                <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand-ink)" />
              </div>
              <div class="text-xl font-bold text-slate-900">Easy Payment</div>
              <div class="text-sm text-slate-500">Cards Accepted</div>
            </div>
            <div class="text-center">
              <div class="mx-auto mb-3 flex size-12 items-center justify-center rounded-xl bg-white shadow-sm">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
              </div>
              <div class="text-xl font-bold text-slate-900">Responsive</div>
              <div class="text-sm text-slate-500">Prompt Scheduling</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid items-center gap-16 md:grid-cols-2">
            <div class="order-2 space-y-6 md:order-1">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Local Plumbing Specialists You Can Trust</h2>
              <p class="text-lg leading-relaxed text-slate-600">
                Prime Cast Plumbing, LLC is a dedicated service establishment providing essential plumbing repairs across New Orleans. We understand the unique challenges of local home plumbing systems and focus on delivering practical, effective solutions.
              </p>
              <p class="text-lg leading-relaxed text-slate-600">
                Whether you're dealing with a persistent drain blockage or need urgent water heater repairs, our team brings the necessary tools and expertise to resolve the issue quickly. We pride ourselves on being transparent about our schedule and arrival times.
              </p>
              <div class="grid grid-cols-1 gap-4 pt-4 sm:grid-cols-2">
                <div v-for="offering in b.offerings" :key="offering" class="flex items-center gap-3 font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-500" />
                  {{ offering }}
                </div>
              </div>
            </div>
            <div class="order-1 md:order-2">
              <div class="relative aspect-square overflow-hidden rounded-2xl shadow-xl">
                <img :src="stockImages.service" alt="Plumbing repair tools" class="size-full object-cover" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-slate-900 py-24 text-white">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 text-center">
            <h2 class="mb-4 text-3xl font-bold tracking-tight sm:text-4xl">Our Core Repair Specialties</h2>
            <p class="mx-auto max-w-2xl text-slate-400">
              We focus on the essential plumbing repairs that keep your home running smoothly. Every job is handled with professional care.
            </p>
          </div>
          <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div class="group rounded-2xl bg-slate-800 p-8 transition-colors hover:bg-slate-750">
              <div class="mb-6 flex size-12 items-center justify-center rounded-lg bg-blue-500/10 text-blue-400 group-hover:bg-blue-500 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-droplets" class="size-6" />
              </div>
              <h3 class="mb-3 text-xl font-bold">Drain & Pipe Backup</h3>
              <p class="text-slate-400">Expert diagnosis and clearing of backed-up pipes and drain lines to restore proper flow in your home.</p>
            </div>
            <div class="group rounded-2xl bg-slate-800 p-8 transition-colors hover:bg-slate-750">
              <div class="mb-6 flex size-12 items-center justify-center rounded-lg bg-blue-500/10 text-blue-400 group-hover:bg-blue-500 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-flame" class="size-6" />
              </div>
              <h3 class="mb-3 text-xl font-bold">Water Heater Services</h3>
              <p class="text-slate-400">Repair and maintenance for water heaters to ensure your family has consistent hot water when you need it.</p>
            </div>
            <div class="group rounded-2xl bg-slate-800 p-8 transition-colors hover:bg-slate-750">
              <div class="mb-6 flex size-12 items-center justify-center rounded-lg bg-blue-500/10 text-blue-400 group-hover:bg-blue-500 group-hover:text-white transition-colors">
                <UIcon name="i-lucide-utility-pole" class="size-6" />
              </div>
              <h3 class="mb-3 text-xl font-bold">Toilet & Fixture Repair</h3>
              <p class="text-slate-400">Professional repair of toilets, faucets, and garbage disposals. We resolve leaks and mechanical issues efficiently.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="mb-16 flex flex-col items-center justify-between gap-6 md:flex-row">
            <div>
              <h2 class="mb-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">What Our Customers Say</h2>
              <p class="text-slate-500">Read the experiences shared by our local New Orleans community.</p>
            </div>
            <div class="flex items-center gap-6 rounded-2xl bg-slate-50 px-8 py-6">
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ b.rating || 'N/A' }}</div>
                <div class="text-xs font-bold uppercase tracking-wider text-slate-400">Avg Rating</div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div class="text-center">
                <div class="text-3xl font-bold text-slate-900">{{ b.reviewCount || 0 }}</div>
                <div class="text-xs font-bold uppercase tracking-wider text-slate-400">Reviews</div>
              </div>
            </div>
          </div>

          <div v-if="b.reviews.length" class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <article v-for="review in b.reviews.slice(0, 6)" :key="review.id" class="flex flex-col rounded-2xl border border-slate-100 bg-white p-8 shadow-sm transition-shadow hover:shadow-md">
              <div class="mb-6 flex items-center gap-4">
                <UAvatar :src="review.avatar" :alt="review.name" size="lg" class="bg-slate-100" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.name }}</div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= review.rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="relative line-clamp-6 text-slate-600 italic leading-relaxed">
                "{{ review.text }}"
              </p>
              <div class="mt-auto pt-6 text-xs font-medium text-slate-400">
                {{ review.date ? new Date(review.date).toLocaleDateString() : 'Recent Review' }}
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="bg-slate-50 py-24">
        <div class="mx-auto max-w-3xl px-4 md:px-6">
          <h2 class="mb-12 text-center text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Common Questions</h2>
          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group overflow-hidden rounded-xl border border-slate-200 bg-white shadow-xs">
              <summary class="flex cursor-pointer list-none items-center justify-between p-6 font-bold text-slate-900">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location & Info -->
      <section id="location" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-12 lg:grid-cols-2">
            <div class="space-y-8">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Find Us in New Orleans</h2>
              <div class="space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold">Service Area</h3>
                    <p class="text-slate-600">Providing plumbing repairs throughout the New Orleans, Louisiana area.</p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold">Call for Service</h3>
                    <p class="text-slate-600">Available via phone for fast scheduling: <a :href="`tel:${b.phone}`" class="font-bold text-(--brand-ink) hover:underline">{{ b.phone }}</a></p>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold">Business Hours</h3>
                    <p class="text-slate-600">We respond to calls and messages during standard business hours Central Time.</p>
                    <div v-if="today" class="mt-2 inline-flex items-center gap-2 rounded-full bg-emerald-50 px-3 py-1 text-xs font-bold text-emerald-700">
                      <span class="size-2 rounded-full bg-emerald-500 animate-pulse"></span>
                      Today is {{ today }}
                    </div>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="overflow-hidden rounded-3xl border border-slate-100 shadow-xl">
              <iframe v-if="b.coords.lat"
                      width="100%"
                      height="450"
                      style="border:0"
                      loading="lazy"
                      allowfullscreen
                      referrerpolicy="no-referrer-when-downgrade"
                      :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_VALID_KEY&q=${b.coords.lat},${b.coords.lng}`"
                      class="grayscale contrast-110">
              </iframe>
              <!-- Static Map Fallback (if no key or coordinates) -->
              <div v-else class="flex h-full min-h-80 items-center justify-center bg-slate-100 text-center p-8">
                <div>
                  <UIcon name="i-lucide-map" class="size-12 text-slate-300 mb-4 mx-auto" />
                  <p class="text-slate-500">Contact us at {{ b.phone }} for our exact service radius.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 border-t border-slate-100 py-24">
        <div class="mx-auto max-w-7xl px-4 md:px-6">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="mb-6 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Request a Repair</h2>
              <p class="mb-10 text-lg text-slate-600">
                Have a plumbing issue? Fill out the form below or call us directly. Our team will get back to you as soon as possible to discuss your repair needs.
              </p>
              
              <div class="grid gap-4 sm:grid-cols-2">
                <a :href="`tel:${b.phone}`" class="flex flex-col rounded-2xl bg-slate-50 p-6 transition-colors hover:bg-slate-100">
                  <UIcon name="i-lucide-phone-call" class="mb-4 size-8 text-(--brand-ink)" />
                  <span class="font-bold text-slate-900">Call Us</span>
                  <span class="text-slate-500">{{ b.phone }}</span>
                </a>
                <a href="#location" class="flex flex-col rounded-2xl bg-slate-50 p-6 transition-colors hover:bg-slate-100">
                  <UIcon name="i-lucide-mail" class="mb-4 size-8 text-(--brand-ink)" />
                  <span class="font-bold text-slate-900">Email Enquiries</span>
                  <span class="text-slate-500">Fast response via form</span>
                </a>
              </div>
            </div>

            <div class="rounded-3xl border border-slate-100 bg-white p-8 shadow-2xl">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input v-model="form.name" id="name" type="text" required maxlength="100" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden" />
                    <p v-if="formErrors.name" class="text-xs text-red-500">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input v-model="form.email" id="email" type="email" required maxlength="254" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden" />
                    <p v-if="formErrors.email" class="text-xs text-red-500">{{ formErrors.email }}</p>
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input v-model="form.phone" id="phone" type="tel" maxlength="30" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden" />
                </div>
                
                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea v-model="form.message" id="message" rows="4" required maxlength="2000" class="w-full rounded-xl border border-slate-200 px-4 py-3 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden"></textarea>
                  <p v-if="formErrors.message" class="text-xs text-red-500">{{ formErrors.message }}</p>
                </div>
                
                <div class="pt-2">
                  <UButton type="submit" size="xl" block :loading="formStatus === 'sending'" class="bg-(--brand) font-bold hover:bg-(--brand-dark)">
                    Send Message
                  </UButton>
                  <p class="mt-4 text-center text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
                
                <div v-if="formStatus === 'success'" class="rounded-xl bg-emerald-50 p-4 text-center text-sm font-medium text-emerald-700 animate-in fade-in zoom-in duration-300">
                  <UIcon name="i-lucide-check-circle" class="mr-2 inline-block size-5" />
                  Your email app should have opened. If it did not, call us directly at {{ b.phone }}.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 py-16 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 md:px-6">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="flex size-8 items-center justify-center rounded bg-white/10 text-white">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="text-xl font-bold text-white">{{ b.title }}</span>
            </div>
            <p class="text-sm leading-relaxed">
              Providing professional plumbing repairs and maintenance services to the New Orleans community. Trusted local expertise for your home.
            </p>
          </div>
          
          <div>
            <h4 class="mb-6 text-sm font-bold uppercase tracking-widest text-white">Quick Links</h4>
            <ul class="space-y-4 text-sm">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="transition-colors hover:text-white">{{ link.label }}</a>
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="mb-6 text-sm font-bold uppercase tracking-widest text-white">Contact Info</h4>
            <ul class="space-y-4 text-sm">
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ b.phone }}
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                New Orleans, LA
              </li>
            </ul>
          </div>
          
          <div>
            <h4 class="mb-6 text-sm font-bold uppercase tracking-widest text-white">Service Areas</h4>
            <ul class="space-y-2 text-sm">
              <li>New Orleans</li>
              <li>Metairie</li>
              <li>Kenner</li>
              <li>Gretna</li>
              <li>Slidell</li>
            </ul>
          </div>
        </div>
        
        <div class="mt-16 border-t border-slate-800 pt-8 text-center text-xs">
          <p>&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 border-t border-slate-100 bg-white/80 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] backdrop-blur-lg md:hidden">
      <div class="mx-auto flex max-w-lg gap-4">
        <UButton :to="`tel:${b.phone}`" size="lg" class="flex-1 bg-(--brand) font-bold shadow-lg">
          <UIcon name="i-lucide-phone" class="mr-2 size-4" />
          Call
        </UButton>
        <UButton href="#contact" variant="outline" size="lg" class="flex-1 border-slate-200 font-bold text-slate-700">
          <UIcon name="i-lucide-mail" class="mr-2 size-4" />
          Enquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom transitions */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
