<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * ARCHETYPE: Home & Trade Services (Plumbing)
 * BRANDING: Trust, Reliability, Technical Expertise
 * COLOR: Royal Blue (#1E40AF) for confidence and water association
 */

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING & NORMALIZATION ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {})

// Helper: Clean and normalize strings
const cleanStr = (val: any) => typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
const isNonEmpty = (val: any) => !!cleanStr(val)

// Helper: Safe coordinate parsing
const safeCoord = (val: any) => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Helper: Social/External link validation
const isValidUrl = (url: string) => {
  try {
    const u = new URL(url)
    return u.protocol === 'http:' || u.protocol === 'https:'
  } catch {
    return false
  }
}

// --- BUSINESS LOGIC ---
const businessTitle = computed(() => cleanStr(b.value?.title) || 'Prime Cast Plumbing, LLC')
const category = computed(() => cleanStr(b.value?.category) || 'Plumber')
const phone = computed(() => cleanStr(b.value?.phone))
const rating = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)
const locationCity = computed(() => cleanStr(b.value?.complete_address?.city) || 'New Orleans Area')

// Image Logic: Prioritize actual -> thumbnail -> professional stock
const heroImage = computed(() => {
  if (b.value?.images?.[0]?.image) return b.value.images[0].image
  if (b.value?.thumbnail) return b.value.thumbnail
  return 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?q=80&w=1200&auto=format&fit=crop' // Professional plumbing stock
})

const galleryImages = computed(() => {
  const imgs = (b.value?.images || []).map((i: any) => i.image).filter(Boolean)
  return [...new Set(imgs)].slice(0, 6)
})

// Reviews Logic: Deduplicate and filter for meaningful feedback
const selectedReviews = computed(() => {
  const all = [...(b.value?.user_reviews || []), ...(b.value?.user_reviews_extended || [])]
  const seenIds = new Set()
  return all.filter(r => {
    if (!r?.review_id || seenIds.has(r.review_id)) return false
    seenIds.add(r.review_id)
    return isNonEmpty(r.Description || r.text_original) && (r.Rating >= 4 || r.rating_float >= 4)
  }).slice(0, 6)
})

// --- STATE & UI ---
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = ref({ name: '', email: '', phone: '', message: '', website: '' })

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- FORM HANDLING ---
const handleContactSubmit = () => {
  if (formData.value.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!formData.value.name || !formData.value.email || !formData.value.message) return

  formStatus.value = 'sending'
  
  // Simulation for UX then mailto trigger
  setTimeout(() => {
    const subject = encodeURIComponent(`Enquiry from ${formData.value.name} - Prime Cast Website`)
    const body = encodeURIComponent(
      `Name: ${formData.value.name}\n` +
      `Email: ${formData.value.email}\n` +
      `Phone: ${formData.value.phone || 'N/A'}\n\n` +
      `Message:\n${formData.value.message}`
    )
    
    const mailto = `mailto:?subject=${subject}&body=${body}`
    window.location.href = mailto
    formStatus.value = 'success'
  }, 600)
}

// --- SEO & SCHEMA ---
useSeoMeta({
  title: `${businessTitle.value} | Professional ${category.value} in ${locationCity.value}`,
  description: `Need expert plumbing in ${locationCity.value}? ${businessTitle.value} offers professional repair services for residential and commercial needs. Rated ${rating.value}/5.`,
  ogTitle: `${businessTitle.value} | Expert ${category.value}`,
  ogDescription: `Reliable plumbing services in ${locationCity.value}. Get in touch for professional repair services today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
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
    name: businessTitle.value,
    address: {
      addressLocality: locationCity.value,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
    },
    geo: {
      latitude: safeCoord(b.value?.latitude),
      longitude: safeCoord(b.value?.longitude || b.value?.longtitude),
    },
    telephone: phone.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    } : undefined
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-gray-900 bg-white selection:bg-blue-100"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <div class="flex items-center gap-2">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shrink-0">
              <UIcon name="i-lucide-wrench" class="size-6" />
            </div>
            <span class="font-bold text-xl tracking-tight line-clamp-1">{{ businessTitle }}</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-gray-600">
            <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
            <UButton v-if="phone" :to="`tel:${phone}`" color="blue" size="md" class="bg-(--brand) hover:bg-(--brand-dark) rounded-full px-6">
              Call {{ phone }}
            </UButton>
          </nav>

          <!-- Mobile Menu Trigger -->
          <button @click="mobileMenuOpen = !mobileMenuOpen" 
            class="md:hidden p-2 rounded-lg text-gray-500 hover:bg-gray-50 outline-hidden"
            :aria-expanded="mobileMenuOpen">
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4">
        <div v-if="mobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 absolute w-full shadow-lg overflow-hidden">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a href="#about" @click="mobileMenuOpen = false" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">About Us</a>
            <a href="#services" @click="mobileMenuOpen = false" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">Our Services</a>
            <a href="#reviews" @click="mobileMenuOpen = false" class="block px-3 py-4 text-base font-medium text-gray-900 border-b border-gray-50">Customer Feedback</a>
            <a href="#contact" @click="mobileMenuOpen = false" class="block px-3 py-4 text-base font-medium text-gray-900">Contact</a>
            <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) mt-4">
              Call Us Now
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main class="grow">
      <!-- Hero Section -->
      <section class="relative bg-gray-950 text-white py-20 md:py-32 overflow-hidden">
        <img :src="heroImage" alt="Plumbing Expertise" 
          class="absolute inset-0 w-full h-full object-cover opacity-40" 
          loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
        <div class="absolute inset-0 bg-linear-to-b from-black/60 to-black/20"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center md:text-left">
          <div class="inline-flex items-center gap-2 px-3 py-1 bg-white/10 backdrop-blur-md rounded-full text-sm font-medium mb-6 border border-white/20">
            <UIcon name="i-lucide-check-circle-2" class="size-4 text-blue-400" />
            <span>Trusted Professional Plumbing</span>
          </div>
          <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight mb-6 text-balance">
            Reliable Plumbing Solutions for <span class="text-blue-400">{{ locationCity }}</span>
          </h1>
          <p class="text-lg md:text-xl text-gray-200 max-w-2xl mb-10 text-pretty">
            Providing expert repair and maintenance services. We specialize in diagnosing complex plumbing issues and delivering lasting results for your home or business.
          </p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
            <UButton size="xl" color="blue" to="#contact" class="bg-(--brand) hover:bg-(--brand-dark) px-8 font-bold rounded-lg shadow-lg">
              Get an Estimate
            </UButton>
            <UButton v-if="phone" size="xl" variant="outline" color="white" :to="`tel:${phone}`" class="px-8 border-white/30 backdrop-blur-sm rounded-lg">
              Call {{ phone }}
            </UButton>
          </div>
          
          <div v-if="rating > 0" class="mt-12 flex items-center justify-center md:justify-start gap-4">
            <div class="flex text-yellow-400">
              <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
            </div>
            <span class="text-sm font-medium">{{ rating }} Rating ({{ reviewCount }} Reviews)</span>
          </div>
        </div>
      </section>

      <!-- Stats Bar -->
      <div class="bg-white py-8 border-b border-gray-100">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div class="text-center md:border-r border-gray-100 last:border-0">
            <p class="text-2xl font-bold text-(--brand-ink)">{{ rating > 0 ? rating : 'Top' }}</p>
            <p class="text-xs text-gray-500 uppercase tracking-widest font-bold mt-1">Quality Rating</p>
          </div>
          <div class="text-center md:border-r border-gray-100 last:border-0">
            <p class="text-2xl font-bold text-(--brand-ink)">{{ reviewCount > 0 ? reviewCount : '10+' }}</p>
            <p class="text-xs text-gray-500 uppercase tracking-widest font-bold mt-1">Total Reviews</p>
          </div>
          <div class="text-center md:border-r border-gray-100 last:border-0">
            <p class="text-2xl font-bold text-(--brand-ink)">Licensed</p>
            <p class="text-xs text-gray-500 uppercase tracking-widest font-bold mt-1">Verified Plumber</p>
          </div>
          <div class="text-center">
            <p class="text-2xl font-bold text-(--brand-ink)">Local</p>
            <p class="text-xs text-gray-500 uppercase tracking-widest font-bold mt-1">{{ locationCity }}</p>
          </div>
        </div>
      </div>

      <!-- About Section -->
      <section id="about" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <img src="https://images.unsplash.com/photo-1542013936693-884638332954?q=80&w=800&auto=format&fit=crop" 
                alt="Expert Plumber Working" 
                class="rounded-2xl shadow-2xl z-10 relative object-cover aspect-4/3" loading="lazy" />
              <div class="absolute -bottom-6 -right-6 size-48 bg-(--brand-soft) rounded-2xl -z-10"></div>
            </div>
            <div>
              <h2 class="text-blue-600 font-bold tracking-wider uppercase text-sm mb-3">Professional Excellence</h2>
              <h3 class="text-3xl md:text-4xl font-bold mb-6 text-gray-900">{{ businessTitle }}</h3>
              <p class="text-lg text-gray-600 mb-6 leading-relaxed">
                As a dedicated service establishment in the {{ locationCity }} area, we take pride in our technical expertise and commitment to solving plumbing problems correctly the first time. Whether you're dealing with a routine leak or a complex installation issue, we bring professional diagnostic tools and industry knowledge to every job site.
              </p>
              <div class="space-y-4 mb-8">
                <div v-if="b.about?.[0]?.options" class="flex flex-wrap gap-2">
                  <template v-for="opt in b.about[0].options">
                    <UBadge v-if="opt.enabled" :key="opt.name" color="blue" variant="subtle" size="lg" class="rounded-full px-4 py-1">
                      {{ opt.name }}
                    </UBadge>
                  </template>
                </div>
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 shrink-0 mt-1">
                    <UIcon name="i-lucide-award" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900">Warranty Assignments</h4>
                    <p class="text-gray-600 text-sm">Experienced with American Home Shield and other home warranty providers for seamless service delivery.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 scroll-mt-20 bg-white">
        <div class="max-w-7xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold mb-4">Complete Plumbing Support</h2>
            <p class="text-gray-500 max-w-2xl mx-auto">Expert diagnosis and repair for all residential systems.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="p-8 border border-gray-100 rounded-2xl hover:shadow-xl transition-all duration-300 bg-white group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-3">General Repairs</h4>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                From leaky faucets to pipe bursts, we handle all types of standard plumbing repairs with precision and care.
              </p>
              <ul class="text-xs text-gray-500 space-y-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-green-500" /> Leak Detection</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-green-500" /> Pipe Maintenance</li>
              </ul>
            </div>

            <!-- Service 2 -->
            <div class="p-8 border border-gray-100 rounded-2xl hover:shadow-xl transition-all duration-300 bg-white group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-thermometer" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-3">Water Heaters</h4>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Specialized installation and maintenance of hot water systems, ensuring consistent temperature and efficiency.
              </p>
              <ul class="text-xs text-gray-500 space-y-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-green-500" /> Installation</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-green-500" /> Performance Checks</li>
              </ul>
            </div>

            <!-- Service 3 -->
            <div class="p-8 border border-gray-100 rounded-2xl hover:shadow-xl transition-all duration-300 bg-white group">
              <div class="size-14 bg-(--brand-soft) rounded-xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-pipette" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-3">Drain & Sewer</h4>
              <p class="text-gray-600 text-sm leading-relaxed mb-4">
                Advanced drain cleaning and sewer line inspections to identify and remove blockages before they cause damage.
              </p>
              <ul class="text-xs text-gray-500 space-y-2">
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-green-500" /> Clog Removal</li>
                <li class="flex items-center gap-2"><UIcon name="i-lucide-check" class="size-3 text-green-500" /> Line Snaking</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us Section -->
      <section class="py-20 bg-gray-900 text-white overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-blue-400 font-bold tracking-widest uppercase text-sm mb-4">Why Choose Us</h2>
            <h3 class="text-3xl md:text-5xl font-bold mb-8 leading-tight">The Prime Standard in Local Plumbing</h3>
            
            <div class="space-y-8">
              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-blue-500/20 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-clock" class="size-6 text-blue-400" />
                </div>
                <div>
                  <h4 class="text-lg font-bold mb-1">Prompt Response</h4>
                  <p class="text-gray-400">Reviewers highlight our ability to make time for urgent calls, even during busy schedules or inclement weather.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-blue-500/20 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-search" class="size-6 text-blue-400" />
                </div>
                <div>
                  <h4 class="text-lg font-bold mb-1">Thorough Diagnosis</h4>
                  <p class="text-gray-400">We explain the issue from start to finish, providing suggestions on how to prevent recurring problems.</p>
                </div>
              </div>
              <div class="flex gap-4">
                <div class="size-12 rounded-xl bg-blue-500/20 flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-smile" class="size-6 text-blue-400" />
                </div>
                <div>
                  <h4 class="text-lg font-bold mb-1">Professional Communication</h4>
                  <p class="text-gray-400">Our team keeps you informed throughout the process, from en-route notifications to final repairs.</p>
                </div>
              </div>
            </div>
          </div>
          <div class="relative lg:h-full flex items-center justify-center">
             <div class="grid grid-cols-2 gap-4">
               <img src="https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?q=80&w=400&auto=format&fit=crop" class="rounded-xl shadow-lg mt-8" loading="lazy" />
               <img src="https://images.unsplash.com/photo-1517646281553-9b08d93e56f2?q=80&w=400&auto=format&fit=crop" class="rounded-xl shadow-lg" loading="lazy" />
             </div>
             <div class="absolute -top-10 -right-10 size-64 bg-blue-600/10 rounded-full blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" v-if="selectedReviews.length > 0" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold mb-4">Selected Customer Feedback</h2>
              <p class="text-gray-500">Real experiences from our local New Orleans community.</p>
            </div>
            <div v-if="rating" class="flex flex-col items-center md:items-end">
              <div class="text-4xl font-black text-gray-900">{{ rating.toFixed(1) }}</div>
              <div class="flex text-yellow-400 my-1">
                <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4" />
              </div>
              <span class="text-sm text-gray-400 font-medium">{{ reviewCount }} Reviews</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in selectedReviews" :key="review.review_id" 
              class="bg-gray-50 p-8 rounded-2xl flex flex-col h-full border border-gray-100 hover:border-blue-200 transition-colors">
              <div class="flex items-center gap-3 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-blue-100" />
                <div>
                  <h5 class="font-bold text-gray-900 line-clamp-1">{{ review.Name }}</h5>
                  <div class="flex text-yellow-400 scale-75 origin-left">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" />
                  </div>
                </div>
              </div>
              <blockquote class="text-gray-600 text-sm leading-relaxed mb-6 italic grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <time class="text-xs text-gray-400 font-medium">{{ review.When }} via Google</time>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-20 bg-gray-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info & Hours -->
            <div>
              <h2 class="text-3xl font-bold mb-8">Get In Touch</h2>
              <div class="space-y-8">
                <div class="flex gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 border border-gray-100">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900 mb-1">Phone Number</h4>
                    <a v-if="phone" :href="`tel:${phone}`" class="text-lg font-bold text-(--brand-ink) hover:underline">{{ phone }}</a>
                    <p v-else class="text-gray-500">Contact us via our message form.</p>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 border border-gray-100">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h4 class="font-bold text-gray-900 mb-1">Service Area</h4>
                    <p class="text-gray-600">{{ locationCity }} and surrounding areas</p>
                  </div>
                </div>

                <!-- Hours -->
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100">
                  <h4 class="font-bold text-gray-900 mb-6 flex items-center gap-2">
                    <UIcon name="i-lucide-clock" class="size-5 text-blue-500" />
                    Standard Operating Hours
                  </h4>
                  <div class="space-y-3">
                    <div v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" :key="day"
                      class="flex justify-between items-center text-sm"
                      :class="{ 'font-bold text-(--brand-ink) bg-(--brand-soft) px-3 py-2 rounded-lg': todayDay === day }">
                      <span>{{ day }}</span>
                      <span class="text-gray-500">{{ b.open_hours?.[day] || 'Contact for hours' }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div id="contact" class="bg-white p-8 md:p-12 rounded-3xl shadow-xl border border-gray-100 scroll-mt-24">
              <div class="mb-8">
                <h3 class="text-2xl font-bold mb-2">Send a Message</h3>
                <p class="text-gray-500 text-sm">Fill out the form below and we will prepare an email for you.</p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="formData.website" type="text" tabindex="-1" autocomplete="off">
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-gray-700">Full Name *</label>
                    <input id="name" v-model="formData.name" required type="text" maxlength="100"
                      class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:bg-white outline-hidden transition-all"
                      placeholder="Your Name">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-gray-700">Email Address *</label>
                    <input id="email" v-model="formData.email" required type="email" maxlength="254"
                      class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:bg-white outline-hidden transition-all"
                      placeholder="email@example.com">
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-gray-700">Phone (Optional)</label>
                  <input id="phone" v-model="formData.phone" type="tel" maxlength="30"
                    class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:bg-white outline-hidden transition-all"
                    placeholder="Your Phone">
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-gray-700">Service Request *</label>
                  <textarea id="message" v-model="formData.message" required rows="4" maxlength="2000"
                    class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl focus:ring-2 focus:ring-blue-500 focus:bg-white outline-hidden transition-all resize-none"
                    placeholder="Describe the plumbing issue you're facing..."></textarea>
                </div>

                <div class="pt-2">
                  <p class="text-xs text-gray-400 mb-4 flex items-center gap-2">
                    <UIcon name="i-lucide-info" class="size-3" />
                    This form opens your default email application with the message ready to send.
                  </p>
                  <UButton type="submit" block size="xl" class="bg-(--brand) hover:bg-(--brand-dark) py-4 font-bold shadow-lg shadow-blue-500/20"
                    :loading="formStatus === 'sending'" :disabled="formStatus === 'sending'">
                    {{ formStatus === 'sending' ? 'Preparing...' : 'Prepare Email Message' }}
                  </UButton>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm font-medium border border-green-100" aria-live="polite">
                  Success! Your email app should have opened. If not, please reach out to us at {{ phone || 'our office' }}.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="phone || rating > 0" class="py-20 bg-white">
        <div class="max-w-3xl mx-auto px-4">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details class="group border border-gray-100 rounded-xl bg-gray-50 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold">
                Do you work with home warranty companies?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 text-sm">
                Yes, we frequently work with providers like American Home Shield. We understand the process and documentation required for warranty-covered plumbing repairs.
              </div>
            </details>
            <details class="group border border-gray-100 rounded-xl bg-gray-50 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold">
                What areas in Louisiana do you serve?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 text-sm">
                We primarily serve {{ locationCity }} and surrounding communities. Please contact us with your specific location to confirm service availability.
              </div>
            </details>
            <details class="group border border-gray-100 rounded-xl bg-gray-50 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold">
                What types of plumbing issues can you fix?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-gray-600 text-sm">
                We provide full-spectrum residential plumbing repair services, including drain cleaning, pipe repair, water heater maintenance, and fixture installations.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-950 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </div>
              <span class="font-bold text-xl">{{ businessTitle }}</span>
            </div>
            <p class="text-gray-400 text-sm max-w-sm mb-6 leading-relaxed">
              Professional plumbing experts dedicated to providing {{ locationCity }} with reliable, high-quality residential and commercial service.
            </p>
          </div>
          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-gray-500">Quick Links</h4>
            <ul class="space-y-4 text-sm text-gray-400 font-medium">
              <li><a href="#about" class="hover:text-white transition-colors">About Our Team</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Service Offerings</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Client Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Request Estimate</a></li>
            </ul>
          </div>
          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-gray-500">Service Hours</h4>
            <p class="text-sm text-gray-400 leading-relaxed">
              Open {{ b.open_hours?.Monday || 'Weekdays' }} for expert plumbing assistance.
            </p>
            <div class="mt-6 flex items-center gap-4">
              <UButton v-if="phone" :to="`tel:${phone}`" size="sm" class="bg-white text-gray-950 hover:bg-gray-200 px-4">
                Call Us
              </UButton>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-gray-600">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div v-if="isValidUrl(b.link)" class="flex items-center gap-4">
             <a :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">View on Google Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-4 inset-x-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-gray-900/90 backdrop-blur-lg border border-white/10 rounded-2xl p-3 flex gap-3 shadow-2xl">
        <UButton v-if="phone" :to="`tel:${phone}`" block size="xl" class="bg-(--brand) text-white font-bold grow rounded-xl">
          <UIcon name="i-lucide-phone" class="size-5 mr-2" />
          Call Now
        </UButton>
        <UButton to="#contact" variant="outline" block size="xl" class="border-white/20 text-white font-bold grow rounded-xl">
          <UIcon name="i-lucide-mail" class="size-5 mr-2" />
          Message
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Integration */
:root {
  --brand: #1e40af;
  --brand-dark: #1e3a8a;
  --brand-soft: #eff6ff;
  --brand-ink: #1e3a8a;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}

/* Ensure no horizontal overflow */
body {
  overflow-x: hidden;
  width: 100%;
}
</style>
