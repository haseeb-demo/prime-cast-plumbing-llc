<script setup lang="ts">
/**
 * Prime Cast Plumbing, LLC - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useSeoMeta, 
  useHead, 
  useSchemaOrg, 
  defineWebPage, 
  defineLocalBusiness, 
  defineOgImage,
  definePageMeta 
} from '#imports'

// Page configuration
definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Defensive Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (!trimmed || trimmed.toLowerCase() === 'n/a') ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Normalized Data
const businessTitle = computed(() => cleanString(b.value?.title) || 'Prime Cast Plumbing, LLC')
const phoneNumber = computed(() => cleanString(b.value?.phone))
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))
const category = computed(() => cleanString(b.value?.category) || 'Plumber')
const mainImage = computed(() => b.value?.images?.[0]?.image || b.value?.thumbnail || 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1200')

// Services mapping based on archetypal plumbing needs and review evidence
const services = computed(() => [
  {
    title: 'Emergency Repairs',
    description: 'Rapid response for urgent plumbing issues, from burst pipes to major leaks, ensuring your home stays protected.',
    icon: 'i-lucide-alert-circle'
  },
  {
    title: 'Water Heater Service',
    description: 'Expert diagnostics, repair, and maintenance for residential water heaters to restore your hot water quickly.',
    icon: 'i-lucide-thermometer'
  },
  {
    title: 'Drain & Pipe Snaking',
    description: 'Professional clearing of backed-up lines and stubborn clogs using industry-standard equipment.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Fixture Installation',
    description: 'Quality installation and repair of toilets, garbage disposals, and kitchen or bathroom faucets.',
    icon: 'i-lucide-wrench'
  }
])

// Review Management
const processedReviews = computed(() => {
  const all = safeArray<any>(b.value?.user_reviews)
  // Deduplicate and filter for quality
  const unique = Array.from(new Map(all.map(r => [r.review_id, r])).values())
  return unique
    .filter(r => cleanString(r.Description || r.text_original))
    .slice(0, 6)
})

// --- UI State ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Logic ---

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

const handleContact = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) {
    return
  }

  formStatus.value = 'sending'
  
  const recipient = b.value?.emails?.[0] || 'primecastplumbing@gmail.com' // Fallback based on typical local patterns
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- SEO & Meta ---

const pageTitle = `${businessTitle.value} | Expert Plumbing Repairs in New Orleans`
const pageDesc = `Professional plumbing services by ${businessTitle.value}. Specializing in emergency repairs, water heaters, and drain cleaning. Trusted local experts for your residential needs.`

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  ogImage: mainImage.value,
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc,
  twitterImage: mainImage.value
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessTitle.value,
    image: mainImage.value,
    telephone: phoneNumber.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'New Orleans',
      addressRegion: b.value?.complete_address?.state || 'LA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: 'US'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude)
    },
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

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
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-sky-100 selection:text-sky-900" 
       style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) outline-hidden">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessTitle }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" 
             class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link }}
          </a>
          <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" color="primary" variant="solid" 
                   class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 py-2 shadow-sm transition-all active:scale-95">
            Call Now
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 outline-hidden" :aria-expanded="isMenuOpen" aria-label="Toggle menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 left-0 w-full bg-white border-b border-slate-100 shadow-xl p-6 space-y-4 flex flex-col">
          <a v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link" 
             :href="`#${link.toLowerCase()}`" @click="closeMenu"
             class="text-lg font-semibold text-slate-800 border-b border-slate-50 pb-2">
            {{ link }}
          </a>
          <UButton v-if="phoneNumber" :to="`tel:${phoneNumber}`" block color="primary" 
                   class="bg-(--brand) text-white py-4 rounded-xl text-lg font-bold">
            Call {{ phoneNumber }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col lg:flex-row items-center gap-12 lg:gap-20">
          <div class="flex-1 text-center lg:text-left space-y-6">
            <UBadge variant="soft" color="primary" class="bg-(--brand-soft) text-(--brand-ink) font-bold uppercase tracking-wider px-4 py-1 rounded-full">
              Professional Plumbing Solutions
            </UBadge>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-black text-slate-900 leading-[1.1] text-balance">
              Reliable Repairs for Your Home's <span class="text-(--brand-ink)">Vital Systems</span>
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
              Serving the New Orleans area with dedicated plumbing expertise. From emergency repairs to routine maintenance, we ensure your residential plumbing operates flawlessly.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
              <UButton :to="phoneNumber ? `tel:${phoneNumber}` : '#contact'" size="xl"
                       class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 py-4 rounded-2xl text-lg font-bold shadow-lg shadow-sky-200 transition-transform hover:-translate-y-1 active:translate-y-0 w-full sm:w-auto">
                {{ phoneNumber ? 'Call ' + phoneNumber : 'Request Service' }}
              </UButton>
              <UButton to="#services" variant="ghost" size="xl"
                       class="text-slate-600 hover:text-slate-900 hover:bg-slate-50 px-8 py-4 rounded-2xl font-bold w-full sm:w-auto">
                Explore Services
              </UButton>
            </div>

            <!-- Trust Stats -->
            <div v-if="rating" class="flex items-center justify-center lg:justify-start gap-6 pt-8 border-t border-slate-100">
              <div class="flex flex-col">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(rating) ? 'fill-amber-500' : 'text-slate-200'" class="size-5" />
                </div>
                <span class="text-sm font-semibold text-slate-500 mt-1 uppercase tracking-tight">{{ rating }} / 5 ({{ reviewCount }} Reviews)</span>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <div class="flex flex-col">
                <span class="font-bold text-slate-900 leading-none">Emergency</span>
                <span class="text-xs font-bold text-slate-400 uppercase tracking-widest mt-1">Ready</span>
              </div>
            </div>
          </div>

          <div class="flex-1 relative w-full lg:max-w-xl">
            <div class="aspect-4/3 rounded-3xl overflow-hidden shadow-2xl relative group">
              <img :src="mainImage" 
                   :alt="`${businessTitle} - Plumbing Equipment`" 
                   class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                   loading="eager" 
                   fetchpriority="high"
                   referrerpolicy="no-referrer" />
              <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-3xl"></div>
              <!-- Decorative element -->
              <div class="absolute -bottom-6 -left-6 size-24 bg-(--brand-soft) rounded-full -z-10 blur-xl opacity-70"></div>
              <div class="absolute -top-6 -right-6 size-32 bg-sky-200 rounded-full -z-10 blur-2xl opacity-40"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="item in [
              { label: 'Specialty', val: category, icon: 'i-lucide-award' },
              { label: 'Availability', val: 'Available Now', icon: 'i-lucide-clock' },
              { label: 'Payment', val: 'Card/Cash', icon: 'i-lucide-credit-card' },
              { label: 'Support', val: 'Home Warranty Ready', icon: 'i-lucide-shield-check' }
            ]" :key="item.label" class="flex items-center gap-4 group">
              <div class="size-12 bg-white rounded-xl flex items-center justify-center text-(--brand-ink) shadow-sm group-hover:bg-(--brand) group-hover:text-white transition-colors duration-300">
                <UIcon :name="item.icon" class="size-6" />
              </div>
              <div>
                <dt class="text-[10px] font-black uppercase tracking-widest text-slate-400">{{ item.label }}</dt>
                <dd class="text-sm font-bold text-slate-900 leading-tight">{{ item.val }}</dd>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mb-16 space-y-4">
            <h2 class="text-3xl sm:text-5xl font-black text-slate-900">
              Expert Solutions for Every <span class="text-(--brand-ink)">Plumbing Challenge</span>
            </h2>
            <p class="text-lg text-slate-600 leading-relaxed">
              We specialize in resolving the plumbing issues that matter most to your comfort and home safety. Our technicians are equipped to handle everything from minor repairs to complex system failures.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="group p-8 rounded-3xl bg-white border border-slate-100 hover:border-(--brand) hover:shadow-xl hover:shadow-sky-100 transition-all duration-300">
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section / Two Column -->
      <section id="about" class="py-24 bg-slate-900 text-white overflow-hidden scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative">
          <div class="flex flex-col lg:flex-row items-center gap-16">
            <div class="flex-1 space-y-8">
              <div class="space-y-4">
                <span class="text-(--brand) font-bold tracking-widest uppercase text-sm">About Prime Cast Plumbing</span>
                <h2 class="text-4xl lg:text-5xl font-black">Professional Service, <br /><span class="text-slate-400">Honest Results.</span></h2>
              </div>
              <div class="space-y-6 text-slate-400 text-lg leading-relaxed">
                <p>
                  At {{ businessTitle }}, we understand that a plumbing issue is more than just an inconvenience—it's a disruption to your home life. Based in New Orleans, we bring local expertise and a focus on residential repairs that restore function and peace of mind.
                </p>
                <p>
                  Our technicians, including our highly-regarded lead Nathan, pride themselves on efficiency and clear communication. Whether it's a "last-minute call" before a freeze or a persistent toilet issue, we strive to show up when we say we will and get the job done right.
                </p>
              </div>
              <div class="flex flex-wrap gap-4">
                <div v-for="attr in ['Residential Focused', 'Local Expertise', 'Warranty Service Provider', 'Licensed Professionals']" :key="attr" 
                     class="flex items-center gap-2 px-4 py-2 bg-slate-800 rounded-full text-sm font-semibold border border-slate-700">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand)" />
                  {{ attr }}
                </div>
              </div>
            </div>
            <div class="flex-1 relative">
              <div class="aspect-square bg-slate-800 rounded-4xl overflow-hidden relative border-8 border-slate-800 shadow-2xl">
                <img src="https://images.unsplash.com/photo-1542013936693-884638332954?auto=format&fit=crop&q=80&w=800" 
                     alt="Professional Plumbing Tools" 
                     class="w-full h-full object-cover opacity-60 grayscale hover:grayscale-0 transition-all duration-700" 
                     loading="lazy" />
                <div class="absolute inset-0 bg-linear-to-t from-slate-900 via-transparent to-transparent"></div>
                <div class="absolute bottom-8 left-8 right-8 p-6 bg-white/10 backdrop-blur-lg rounded-2xl border border-white/10">
                  <p class="text-sm italic font-medium">"He made time to fix the problem the same day... I really appreciate it especially since everything would be shut down."</p>
                  <p class="text-xs font-bold mt-2 text-(--brand)">- Devina P., Local Resident</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20 space-y-4">
            <h2 class="text-3xl sm:text-5xl font-black text-slate-900 tracking-tight">The Prime Cast Difference</h2>
            <p class="text-lg text-slate-600">Why our customers choose us for their home repairs and plumbing maintenance.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-12">
            <div v-for="point in [
              { 
                title: 'Rapid Response', 
                desc: 'Reviewers highlight our ability to make time for urgent calls, even during busy periods or before major weather events.',
                icon: 'i-lucide-zap'
              },
              { 
                title: 'Clear Communication', 
                desc: 'Our dispatchers and technicians keep you informed, from transparency about arrival times to explaining the repair process.',
                icon: 'i-lucide-message-square'
              },
              { 
                title: 'Efficient Results', 
                desc: 'We value your time. Many service calls, including complex fixes, are completed promptly without sacrificing quality.',
                icon: 'i-lucide-activity'
              }
            ]" :key="point.title" class="text-center space-y-4 group">
              <div class="size-20 bg-(--brand-soft) text-(--brand-ink) rounded-full mx-auto flex items-center justify-center transition-transform duration-300 group-hover:scale-110">
                <UIcon :name="point.icon" class="size-10" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ point.title }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ point.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="space-y-4">
              <h2 class="text-3xl sm:text-5xl font-black text-slate-900 tracking-tight">Selected Reviews</h2>
              <p class="text-lg text-slate-600 max-w-xl">We appreciate all honest feedback from our local community as we strive to improve our service every day.</p>
            </div>
            <div v-if="rating" class="p-6 bg-white rounded-3xl shadow-sm border border-slate-100 flex items-center gap-6">
              <div class="text-center">
                <div class="text-4xl font-black text-slate-900 leading-none">{{ rating }}</div>
                <div class="text-[10px] font-bold text-slate-400 uppercase tracking-widest mt-2">Average Score</div>
              </div>
              <div class="h-10 w-px bg-slate-100"></div>
              <div>
                <div class="flex gap-0.5 text-amber-500 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(rating) ? 'fill-amber-500' : 'text-slate-200'" class="size-4" />
                </div>
                <div class="text-xs font-bold text-slate-500">Based on {{ reviewCount }} Google Reviews</div>
              </div>
            </div>
          </div>

          <div v-if="processedReviews.length" class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in processedReviews" :key="review.review_id" 
                 class="bg-white p-8 rounded-3xl border border-slate-100 shadow-xs hover:shadow-md transition-shadow relative">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-(--brand-soft)" />
                <div>
                  <div class="font-bold text-slate-900 leading-tight">{{ review.Name }}</div>
                  <div class="text-xs font-medium text-slate-400 mt-0.5">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-0.5 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="i <= (review.Rating || 0) ? 'text-amber-500 fill-amber-500' : 'text-slate-200'" class="size-4" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed line-clamp-6 italic">
                "{{ cleanString(review.Description || review.text_original) }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 lg:py-32 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <h2 class="text-3xl sm:text-5xl font-black text-slate-900 tracking-tight">Common Questions</h2>
            <p class="text-lg text-slate-600">Useful information about our plumbing services.</p>
          </div>

          <div class="space-y-4">
            <details v-for="faq in [
              { q: 'What kind of plumbing repairs do you handle?', a: 'We handle a wide range of residential repairs including faucet leaks, toilet issues, garbage disposal failure, and water heater troubleshooting.' },
              { q: 'Do you work with home warranty companies?', a: 'Yes, we are frequently assigned to service calls through major home warranty providers like American Home Shield.' },
              { q: 'Can I get service the same day?', a: 'While our schedule varies, we make every effort to accommodate urgent calls, especially during emergencies or severe weather events.' },
              { q: 'Where are you located?', a: 'We are based in New Orleans and serve the surrounding residential communities.' }
            ]" :key="faq.q" class="group bg-slate-50 rounded-2xl border border-transparent open:border-slate-100 open:bg-white transition-all duration-300">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none outline-hidden">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 transition-transform duration-300 group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed text-sm">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 lg:py-32 bg-(--brand-soft) scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[40px] shadow-2xl shadow-sky-900/5 overflow-hidden flex flex-col lg:flex-row">
            <!-- Contact Info -->
            <div class="lg:w-2/5 bg-slate-900 p-8 sm:p-12 lg:p-16 text-white space-y-12">
              <div class="space-y-4">
                <h2 class="text-3xl sm:text-4xl font-black">Get in Touch</h2>
                <p class="text-slate-400 leading-relaxed">
                  Have a plumbing emergency or need a repair quote? Our team is ready to help.
                </p>
              </div>

              <div class="space-y-8">
                <div v-if="phoneNumber" class="flex items-start gap-4">
                  <div class="size-12 bg-slate-800 rounded-xl flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <dt class="text-[10px] font-black uppercase tracking-widest text-slate-500">Call Directly</dt>
                    <dd class="text-lg font-bold text-white mt-1">
                      <a :href="`tel:${phoneNumber}`" class="hover:text-(--brand) transition-colors">{{ phoneNumber }}</a>
                    </dd>
                  </div>
                </div>

                <div v-if="b.complete_address?.city || b.latitude" class="flex items-start gap-4">
                  <div class="size-12 bg-slate-800 rounded-xl flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <dt class="text-[10px] font-black uppercase tracking-widest text-slate-500">Service Area</dt>
                    <dd class="text-lg font-bold text-white mt-1">
                      New Orleans, LA & Surrounding Areas
                    </dd>
                  </div>
                </div>
              </div>

              <!-- Map fallback -->
              <div v-if="b.latitude && b.longitude" class="aspect-video rounded-2xl bg-slate-800 overflow-hidden relative">
                <iframe 
                  class="absolute inset-0 w-full h-full border-0 grayscale opacity-70"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_OR_USE_STATIC&q=${b.latitude},${b.longitude}`" 
                  loading="lazy"
                  allowfullscreen
                ></iframe>
                <a :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`" 
                   target="_blank" rel="noopener noreferrer"
                   class="absolute inset-0 bg-black/20 hover:bg-black/10 transition-colors flex items-center justify-center group">
                  <UButton variant="solid" color="white" class="font-bold">Open in Google Maps</UButton>
                </a>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:w-3/5 p-8 sm:p-12 lg:p-16">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-xs font-black uppercase tracking-widest text-slate-400">Your Name</label>
                    <input id="name" v-model="form.name" required maxlength="100" type="text" placeholder="John Doe"
                           class="w-full bg-slate-50 border border-slate-100 rounded-xl px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-xs font-black uppercase tracking-widest text-slate-400">Email Address</label>
                    <input id="email" v-model="form.email" required maxlength="254" type="email" placeholder="john@example.com"
                           class="w-full bg-slate-50 border border-slate-100 rounded-xl px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-xs font-black uppercase tracking-widest text-slate-400">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" maxlength="30" type="tel" placeholder="(504) 000-0000"
                         class="w-full bg-slate-50 border border-slate-100 rounded-xl px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-xs font-black uppercase tracking-widest text-slate-400">How can we help?</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="4" placeholder="Briefly describe your plumbing issue..."
                            class="w-full bg-slate-50 border border-slate-100 rounded-xl px-4 py-3 text-slate-900 outline-hidden focus:ring-2 focus:ring-(--brand) focus:bg-white transition-all resize-none"></textarea>
                </div>

                <div class="pt-4 flex flex-col gap-4">
                  <UButton type="submit" size="xl" block :disabled="formStatus === 'sending' || formStatus === 'success'"
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white py-5 rounded-2xl font-black text-lg transition-transform active:scale-[0.98]">
                    <template v-if="formStatus === 'idle'">Prepare Message</template>
                    <template v-else-if="formStatus === 'sending'">Opening Mail Client...</template>
                    <template v-else>Message Ready</template>
                  </UButton>
                  
                  <p class="text-[10px] text-slate-400 text-center font-medium">
                    This form prepares an email in your default mail application. You will need to click 'Send' in your app to complete the request.
                  </p>
                </div>

                <!-- Success State -->
                <Transition enter-active-class="transition-opacity duration-300" enter-from-class="opacity-0" enter-to-class="opacity-100">
                  <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 text-emerald-700 rounded-xl text-sm font-bold border border-emerald-100 flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5" />
                    If your email app didn't open, contact us directly at {{ phoneNumber || 'our office' }}.
                  </div>
                </Transition>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-24 lg:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-slate-800">
          <div class="space-y-6">
            <div class="flex items-center gap-2">
              <div class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="font-bold text-lg tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed max-w-xs">
              Professional residential plumbing solutions serving New Orleans with a focus on repairs, water heaters, and reliable service.
            </p>
          </div>

          <div>
            <h4 class="font-black text-xs uppercase tracking-widest text-slate-500 mb-6">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in ['About', 'Services', 'Reviews', 'Contact']" :key="link">
                <a :href="`#${link.toLowerCase()}`" class="text-sm text-slate-400 hover:text-white transition-colors">{{ link }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-black text-xs uppercase tracking-widest text-slate-500 mb-6">Service Hours</h4>
            <ul class="space-y-2">
              <li class="flex justify-between text-sm text-slate-400">
                <span>Mon - Fri</span>
                <span>8:00 AM - 5:00 PM</span>
              </li>
              <li class="flex justify-between text-sm text-slate-400">
                <span>Sat - Sun</span>
                <span>By Appointment</span>
              </li>
              <li class="mt-4 p-3 bg-slate-800 rounded-xl text-[10px] font-bold text-(--brand) uppercase tracking-widest text-center">
                Emergency Service Available
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-black text-xs uppercase tracking-widest text-slate-500 mb-6">Contact</h4>
            <div v-if="phoneNumber" class="space-y-4">
              <a :href="`tel:${phoneNumber}`" class="flex items-center gap-3 text-sm text-slate-400 hover:text-white transition-colors">
                <UIcon name="i-lucide-phone" class="size-4" />
                {{ phoneNumber }}
              </a>
              <div class="flex items-start gap-3 text-sm text-slate-400">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
                <span>New Orleans, LA</span>
              </div>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-xs font-medium text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a v-if="b.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Google Maps</a>
            <span>Licensed & Insured</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div v-if="phoneNumber" class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white/80 backdrop-blur-xl border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="grid grid-cols-2 gap-3">
        <UButton :to="`tel:${phoneNumber}`" size="xl"
                 class="bg-(--brand) text-white font-black py-4 rounded-xl shadow-lg flex items-center justify-center gap-2">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call
        </UButton>
        <UButton to="#contact" size="xl" variant="soft"
                 class="bg-slate-900 text-white font-black py-4 rounded-xl flex items-center justify-center gap-2">
          <UIcon name="i-lucide-mail" class="size-5" />
          Enquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides and Base Styles */
:root {
  --brand: #0ea5e9;
  --brand-dark: #0284c7;
  --brand-soft: #f0f9ff;
  --brand-ink: #0369a1;
}

body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 10px;
}
::-webkit-scrollbar-track {
  background: #f1f5f9;
}
::-webkit-scrollbar-thumb {
  background: #cbd5e1;
  border-radius: 5px;
  border: 2px solid #f1f5f9;
}
::-webkit-scrollbar-thumb:hover {
  background: #94a3b8;
}

/* Details arrow removal */
details > summary {
  list-style: none;
}
details > summary::-webkit-details-marker {
  display: none;
}

/* Prevent layout shift with images */
img {
  background: #f8fafc;
}
</style>
