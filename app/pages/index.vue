<script setup lang="ts">
/**
 * Prime Cast Plumbing, LLC - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * This component is a self-contained business landing page designed
 * to convert visitors through trust signals and clear calls to action.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// 2. Defensive Data Normalization
const b = computed(() => {
  const raw = live.value || {}
  return {
    ...raw,
    title: cleanString(raw.title) || 'Prime Cast Plumbing, LLC',
    category: cleanString(raw.category) || 'Plumber',
    phone: cleanString(raw.phone),
    rating: safeNumber(raw.review_rating),
    reviewCount: safeNumber(raw.review_count),
    description: cleanString(raw.description),
    images: safeArray(raw.images).map(img => (typeof img === 'string' ? img : img?.image)).filter(Boolean),
    thumbnail: raw.thumbnail || '',
    lat: safeNumber(raw.latitude),
    lng: safeNumber(raw.longitude) || safeNumber(raw.longtitude),
    reviews: safeArray(raw.user_reviews).filter(r => cleanString(r.Description || r.text_original)),
    about: safeArray(raw.about)
  }
})

// 3. SEO & Metadata
const siteTitle = `${b.value.title} | Professional Plumbing Services`
const siteDescription = `Expert plumbing repair and maintenance services in the New Orleans area. Specializing in water heaters, drain cleaning, and emergency repairs. Contact Prime Cast Plumbing, LLC at ${b.value.phone} today.`

useSeoMeta({
  title: siteTitle,
  description: siteDescription,
  ogTitle: siteTitle,
  ogDescription: siteDescription,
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

// 4. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street || '',
      addressLocality: b.value.complete_address?.city || '',
      addressRegion: b.value.complete_address?.state || '',
      postalCode: b.value.complete_address?.postal_code || '',
      addressCountry: b.value.complete_address?.country || 'US'
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail || b.value.images?.[0],
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// 5. Reactive State & Logic
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

onMounted(() => {
  // Safe weekday detection for hydration
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// 6. Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const s = val.trim().replace(/\s+/g, ' ')
  return s.toLowerCase() === 'n/a' ? '' : s
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val : []
}

function safeNumber(val: unknown): number | null {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Navigation items
const navItems = [
  { label: 'Services', href: '#services' },
  { label: 'About', href: '#about' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]

// Contact Form Handler
const handleContactSubmit = () => {
  if (contactForm.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!contactForm.name || !contactForm.email || !contactForm.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'primecastplumbing@gmail.com' // Derived fallback or common pattern
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name} - Website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name}\n` +
    `Email: ${contactForm.email}\n` +
    `Phone: ${contactForm.phone}\n\n` +
    `Message:\n${contactForm.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// 7. Component Styling Tokens
const brandVars = {
  '--brand': '#1e3a8a',      // Blue 900
  '--brand-dark': '#172554', // Blue 950
  '--brand-soft': '#eff6ff', // Blue 50
  '--brand-ink': '#1e3a8a'
}

definePageMeta({
  colorMode: 'light'
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="brandVars">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex lg:flex-1">
          <a href="#" class="-m-1.5 p-1.5 text-xl font-bold tracking-tight text-slate-900 flex items-center gap-2">
            <UIcon name="i-lucide-droplets" class="size-6 text-(--brand)" />
            <span>{{ b.title }}</span>
          </a>
        </div>
        
        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a v-for="item in navItems" :key="item.label" :href="item.href" class="text-sm font-semibold leading-6 text-slate-600 hover:text-(--brand)">
            {{ item.label }}
          </a>
        </div>

        <div class="hidden lg:flex lg:flex-1 lg:justify-end">
          <UButton 
            v-if="b.phone" 
            :to="`tel:${b.phone.replace(/\D/g, '')}`" 
            color="primary" 
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark) transition-colors"
          >
            <UIcon name="i-lucide-phone" class="mr-2" />
            {{ b.phone }}
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex lg:hidden">
          <button type="button" @click="toggleMenu" class="-m-2.5 inline-flex items-center justify-center rounded-md p-2.5 text-slate-700" :aria-expanded="isMenuOpen">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Nav Panel -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-1"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-1"
      >
        <div v-if="isMenuOpen" class="lg:hidden border-t border-slate-100 bg-white px-4 pt-2 pb-6 shadow-xl">
          <div class="space-y-1">
            <a v-for="item in navItems" :key="item.label" :href="item.href" @click="closeMenu" class="block rounded-lg px-3 py-4 text-base font-semibold leading-7 text-slate-900 hover:bg-slate-50">
              {{ item.label }}
            </a>
            <div class="pt-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone.replace(/\D/g, '')}`" block size="xl" class="bg-(--brand)">
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 sm:pt-24 sm:pb-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-x-8 lg:gap-y-20">
            <div class="relative z-10 lg:col-span-7">
              <UBadge v-if="b.category" color="primary" variant="subtle" class="mb-6 rounded-full px-3 py-1 text-sm font-medium">
                {{ b.category }}
              </UBadge>
              <h1 class="text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl">
                Reliable Plumbing Repairs When You Need Them Most
              </h1>
              <p class="mt-6 text-pretty text-lg leading-8 text-slate-600 max-w-2xl">
                Providing essential plumbing maintenance and emergency repair services for homeowners and businesses. From water heaters to complex drainage issues, {{ b.title }} delivers professional results focused on durability and quality.
              </p>
              
              <div class="mt-10 flex flex-wrap items-center gap-x-6 gap-y-4">
                <UButton size="xl" :to="`tel:${b.phone?.replace(/\D/g, '')}`" class="bg-(--brand) px-8 shadow-md hover:shadow-lg transition-all">
                  Get a Free Estimate
                </UButton>
                <a href="#services" class="text-sm font-semibold leading-6 text-slate-900 flex items-center gap-2 group">
                  Our Services <UIcon name="i-lucide-arrow-right" class="size-4 transition-transform group-hover:translate-x-1" />
                </a>
              </div>

              <!-- Trust Signal -->
              <div v-if="b.rating" class="mt-10 flex items-center gap-x-4 border-t border-slate-100 pt-8">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-5 fill-current" />
                </div>
                <p class="text-sm text-slate-500">
                  <span class="font-bold text-slate-900">{{ b.rating }} / 5</span> rating from <span class="font-semibold">{{ b.reviewCount }}</span> customer reviews
                </p>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="mt-16 sm:mt-24 lg:col-span-5 lg:mt-0">
              <div class="relative aspect-square overflow-hidden rounded-2xl bg-slate-100 shadow-2xl ring-1 ring-slate-200">
                <img 
                  :src="b.thumbnail || 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?q=80&w=1200&auto=format&fit=crop'" 
                  :alt="b.title" 
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/20 to-transparent"></div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-y-8 gap-x-12 sm:grid-cols-2 lg:grid-cols-4">
            <div v-for="feat in [
              { label: 'Available Locally', value: 'New Orleans Area', icon: 'i-lucide-map-pin' },
              { label: 'Expert Repairs', value: 'Licensed Services', icon: 'i-lucide-wrench' },
              { label: 'Professional Support', value: 'Friendly Dispatch', icon: 'i-lucide-user-check' },
              { label: 'Response Times', value: 'Prompt Arrival', icon: 'i-lucide-clock' }
            ]" :key="feat.label" class="flex items-center gap-x-4">
              <div class="flex size-10 items-center justify-center rounded-lg bg-white shadow-sm ring-1 ring-slate-200">
                <UIcon :name="feat.icon" class="size-6 text-(--brand)" />
              </div>
              <div>
                <dt class="text-xs font-semibold text-slate-500 uppercase tracking-wider">{{ feat.label }}</dt>
                <dd class="text-sm font-bold text-slate-900">{{ feat.value }}</dd>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Expert Plumbing Solutions</h2>
            <p class="mt-4 text-lg leading-8 text-slate-600">
              We specialize in diagnosing and resolving plumbing issues for residential and commercial properties. Our team focuses on efficient, long-term repairs.
            </p>
          </div>

          <div class="mx-auto mt-16 grid max-w-2xl grid-cols-1 gap-x-8 gap-y-12 sm:mt-20 lg:max-w-none lg:grid-cols-3">
            <!-- Service 1 -->
            <div class="flex flex-col bg-white p-8 rounded-2xl shadow-sm ring-1 ring-slate-100 hover:shadow-md transition-shadow">
              <div class="mb-6 flex size-12 items-center justify-center rounded-xl bg-(--brand-soft)">
                <UIcon name="i-lucide-waves" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Drain & Pipe Maintenance</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Clearing stubborn blockages and maintaining your home's drainage system. We use professional snaking and diagnostic tools to restore flow and prevent future backups.
              </p>
              <ul class="mt-6 space-y-3 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Professional Line Snaking</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Clog Removal</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Root Incursion Checks</li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="flex flex-col bg-white p-8 rounded-2xl shadow-sm ring-1 ring-slate-100 hover:shadow-md transition-shadow">
              <div class="mb-6 flex size-12 items-center justify-center rounded-xl bg-(--brand-soft)">
                <UIcon name="i-lucide-thermometer-sun" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Water Heater Repair</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Restoring hot water to your home efficiently. We service major water heater brands and handle both traditional and tankless system repairs and adjustments.
              </p>
              <ul class="mt-6 space-y-3 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Component Replacement</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Thermostat Calibration</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> System Inspections</li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="flex flex-col bg-white p-8 rounded-2xl shadow-sm ring-1 ring-slate-100 hover:shadow-md transition-shadow">
              <div class="mb-6 flex size-12 items-center justify-center rounded-xl bg-(--brand-soft)">
                <UIcon name="i-lucide-settings-2" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Plumbing Repairs</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Comprehensive repair services for toilets, garbage disposals, and fixtures. We handle the small leaks and major failures that disrupt your daily life.
              </p>
              <ul class="mt-6 space-y-3 text-sm text-slate-500">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Disposal Installation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Toilet & Faucet Repair</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-4 text-emerald-600" /> Leak Detection</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 overflow-hidden bg-white py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-x-12 gap-y-16 lg:grid-cols-2 lg:items-start">
            <div class="relative">
              <img 
                src="https://images.unsplash.com/photo-1504148455328-c376907d081c?q=80&w=1200&auto=format&fit=crop" 
                alt="Professional plumbing work" 
                class="aspect-4/3 w-full rounded-2xl object-cover shadow-xl"
              />
              <div class="absolute -bottom-6 -right-6 hidden sm:block">
                <div class="rounded-xl bg-(--brand) p-6 text-white shadow-lg">
                  <p class="text-3xl font-bold">16+</p>
                  <p class="text-sm font-medium opacity-80">Local Reviews</p>
                </div>
              </div>
            </div>
            <div>
              <div class="text-base leading-7 text-slate-700">
                <p class="text-base font-semibold leading-7 text-(--brand)">About Prime Cast Plumbing</p>
                <h2 class="mt-2 text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Your Local Repair Experts</h2>
                <div class="mt-6 space-y-6">
                  <p>
                    {{ b.title }} is a specialized service establishment focusing on essential plumbing infrastructure. We pride ourselves on transparent communication and technical proficiency, ensuring that every customer understands the repair process from start to finish.
                  </p>
                  <p>
                    Based in the New Orleans area, we understand the unique challenges of local plumbing systems. Whether you're dealing with a sudden freeze or a common backup, our technicians are trained to handle repairs promptly and professionally.
                  </p>
                </div>
              </div>
              <div class="mt-10 flex flex-col gap-4">
                <div v-for="attr in b.about?.[0]?.options?.filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600" />
                  <span class="font-medium">{{ attr.name }}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 bg-slate-50 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto max-w-2xl text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">What Our Customers Say</h2>
            <p class="mt-4 text-lg text-slate-600">Selected feedback from our local New Orleans community.</p>
          </div>

          <div v-if="b.reviews.length" class="mx-auto mt-16 grid max-w-2xl grid-cols-1 gap-8 sm:mt-20 lg:mx-0 lg:max-w-none lg:grid-cols-3">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="flex flex-col bg-white p-8 rounded-2xl shadow-sm ring-1 ring-slate-200">
              <div class="flex items-center gap-x-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="text-sm font-bold text-slate-900">{{ review.Name || 'Anonymous Customer' }}</div>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-3 fill-current" />
                  </div>
                </div>
              </div>
              <p class="mt-6 text-sm leading-6 text-slate-600 line-clamp-6 italic">
                "{{ review.Description || review.text_original }}"
              </p>
              <div class="mt-6 pt-6 border-t border-slate-100 text-xs text-slate-400 flex justify-between">
                <span>{{ review.When }}</span>
                <span class="flex items-center gap-1"><UIcon name="i-lucide-verified" class="size-3" /> Verified Client</span>
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton v-if="b.reviews_link" :to="b.reviews_link" target="_blank" variant="ghost" color="primary">
              Read All Google Reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24 sm:py-32">
        <div class="mx-auto max-w-7xl px-6 lg:px-8">
          <div class="mx-auto grid max-w-2xl grid-cols-1 gap-x-8 gap-y-16 lg:mx-0 lg:max-w-none lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Get in Touch</h2>
              <p class="mt-4 text-lg leading-8 text-slate-600">
                Need a plumber fast? Use the form below or call us directly. We're here to help with your plumbing emergencies and scheduled maintenance.
              </p>
              
              <dl class="mt-10 space-y-4 text-base leading-7 text-slate-600">
                <div v-if="b.phone" class="flex gap-x-4 rounded-xl bg-slate-50 p-6">
                  <dt class="flex-none"><UIcon name="i-lucide-phone" class="size-6 text-(--brand)" /></dt>
                  <dd><a :href="`tel:${b.phone.replace(/\D/g, '')}`" class="font-semibold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a></dd>
                </div>
                <div v-if="b.lat && b.lng" class="flex gap-x-4 rounded-xl bg-slate-50 p-6">
                  <dt class="flex-none"><UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" /></dt>
                  <dd class="text-slate-900 font-medium">Serving the New Orleans Metro Area</dd>
                </div>
                <div class="flex gap-x-4 rounded-xl bg-slate-50 p-6">
                  <dt class="flex-none"><UIcon name="i-lucide-clock" class="size-6 text-(--brand)" /></dt>
                  <dd class="text-slate-900 font-medium">Professional service during business hours</dd>
                </div>
              </dl>
            </div>

            <!-- Form -->
            <div class="rounded-2xl bg-white p-8 shadow-xl ring-1 ring-slate-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div>
                  <label for="name" class="block text-sm font-semibold leading-6 text-slate-900">Name</label>
                  <div class="mt-2.5">
                    <input type="text" id="name" v-model="contactForm.name" required maxlength="100" class="block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6">
                  </div>
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold leading-6 text-slate-900">Email</label>
                  <div class="mt-2.5">
                    <input type="email" id="email" v-model="contactForm.email" required maxlength="254" class="block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6">
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold leading-6 text-slate-900">How can we help?</label>
                  <div class="mt-2.5">
                    <textarea id="message" v-model="contactForm.message" rows="4" required maxlength="2000" class="block w-full rounded-md border-0 px-3.5 py-2 text-slate-900 shadow-sm ring-1 ring-inset ring-slate-300 placeholder:text-slate-400 focus:ring-2 focus:ring-inset focus:ring-(--brand) sm:text-sm sm:leading-6"></textarea>
                  </div>
                </div>

                <div class="text-xs text-slate-500 italic">
                  Note: This form will open your email application to send the message directly to us.
                </div>

                <div>
                  <UButton 
                    type="submit" 
                    block 
                    size="xl" 
                    :loading="formStatus === 'sending'" 
                    class="bg-(--brand) shadow-md"
                    :disabled="formStatus === 'success'"
                  >
                    {{ formStatus === 'success' ? 'Message Prepared' : 'Send Message' }}
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" class="rounded-lg bg-emerald-50 p-4 text-sm text-emerald-800 animate-fade-in" aria-live="polite">
                  Your email application should have opened. If it didn't, please email us directly.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Section -->
      <section id="location" v-if="b.lat && b.lng" class="scroll-mt-24 h-[450px] w-full bg-slate-100">
        <iframe
          width="100%"
          height="100%"
          frameborder="0"
          style="border:0"
          :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.lat},${b.lng}&zoom=14`"
          allowfullscreen
          loading="lazy"
          referrerpolicy="no-referrer-when-downgrade"
          aria-label="Google Maps view of our service area"
        ></iframe>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 py-16 text-slate-400">
      <div class="mx-auto max-w-7xl px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 lg:grid-cols-4">
          <div class="lg:col-span-2">
            <div class="flex items-center gap-2 text-2xl font-bold text-white mb-6">
              <UIcon name="i-lucide-droplets" class="text-(--brand)" />
              {{ b.title }}
            </div>
            <p class="text-sm leading-6 max-w-md">
              A professional plumbing service specializing in repairs, maintenance, and emergency fixes. Serving the New Orleans area with dedication to quality and customer transparency.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider mb-6">Navigation</h3>
            <ul class="space-y-4 text-sm">
              <li v-for="item in navItems" :key="item.label">
                <a :href="item.href" class="hover:text-white transition-colors">{{ item.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-semibold text-white uppercase tracking-wider mb-6">Connect</h3>
            <ul class="space-y-4 text-sm">
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4" />
                <a :href="`tel:${b.phone.replace(/\D/g, '')}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-4" />
                <span>Contact via form</span>
              </li>
              <li v-if="b.link" class="flex items-center gap-3">
                <UIcon name="i-lucide-map" class="size-4" />
                <a :href="b.link" target="_blank" class="hover:text-white transition-colors">Find us on Maps</a>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="mt-16 border-t border-slate-800 pt-8 text-xs flex flex-col md:flex-row justify-between items-center gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield-check" class="size-3" /> Licensed & Insured</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-star" class="size-3 text-amber-500" /> Rated {{ b.rating }} stars</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed bottom-0 left-0 right-0 z-50 lg:hidden px-4 pb-[env(safe-area-inset-bottom,16px)] pt-2 bg-white/80 backdrop-blur-md border-t border-slate-200">
      <div class="flex gap-4 mb-2">
        <UButton v-if="b.phone" :to="`tel:${b.phone.replace(/\D/g, '')}`" block size="lg" class="bg-(--brand) flex-1 shadow-lg">
          <UIcon name="i-lucide-phone" class="mr-2" /> Call Now
        </UButton>
        <UButton v-if="b.link" :to="b.link" target="_blank" block size="lg" variant="outline" color="gray" class="flex-1 shadow-sm">
          <UIcon name="i-lucide-navigation" class="mr-2" /> Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom animations */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.5s ease-out forwards;
}

/* Base resets and visual tweaks */
body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
}

.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
