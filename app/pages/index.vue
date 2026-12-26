<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// --- DEFENSIVE HELPER FUNCTIONS ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') {
    return ''
  }
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') {
    return null
  }
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function isValidEmail(email: string): boolean {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return emailRegex.test(email)
}

// --- EMBEDDED DATA FALLBACK & SINGLE DATA SOURCE ---
const EMBEDDED_DATA = {
  "longitude": -89.88256349999999,
  "input_id": "6efb621c-7352-4a72-83e7-26d0f62f023e",
  "link": "https://www.google.com/maps/place/Prime+Cast+Plumbing,+LLC/data=!4m7!3m6!1s0xadf8395cdfac54d1:0x89b08633317e693c!8m2!3d30.0326605!4d-89.8825635!16s%2Fg%2F11q85t6mjv!19sChIJ0VSs31w5-K0RPGl-MTOGsIk?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "9921577533529024828",
  "title": "Prime Cast Plumbing, LLC",
  "categories": [
    "Plumber",
    "Service establishment"
  ],
  "category": "Plumber",
  "address": "",
  "open_hours": {},
  "popular_times": {},
  "web_site": "",
  "phone": "(504) 458-7627",
  "plus_code": "",
  "review_count": 16,
  "review_rating": 2.3,
  "reviews_per_rating": {
    "1": 11,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 5
  },
  "latitude": 30.0326605,
  "longtitude": -89.88256349999999,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeHxJ7_UXZnYrV67-Zg2HJ_qKlqKWOGCpaywGjW4uSU4C8Z0mtGVlmo8uSGi8Gy7M424AJcT7kxkCxQDd-oMyBdPT7oTJoubt85livP9CfChXU6_GMUSYmKCGsktroaCLOqddrW=w408-h364-k-no",
  "timezone": "America/Chicago",
  "price_range": "",
  "data_id": "0xadf8395cdfac54d1:0x89b08633317e693c",
  "street_view_url": "",
  "place_id": "ChIJ0VSs31w5-K0RPGl-MTOGsIk",
  "images": [
    {
      "title": "All",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9S1tpwUjz-92H_Hq7nWemSuxFBaWsFOyvxaV7Wjx3bD2AMpnE897pk-Oktc5IPu6hDgtN-jGONNmQ-MKBVJ3tcB9QqR7Ycw5A0MNhDmWtBjdKtuDlTMTMBQPD8_6zHEgN12wdlO=w333-h298-k-no"
    },
    {
      "title": "By owner",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9Q49t8hrAVlgQXyqj_NIjN-R8qAOqbvalnbYQXBYmUnMne8HG6uz9fNLRGXzCtBKjzhbK1uauCO-1_u0dvCX98SzbKCljsnnJyHtXyhB2kdz9JzJKAhi-TlAXGdx7I_WOONJ6Rv=w447-h298-k-no"
    }
  ],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": null,
  "complete_address": {
    "borough": "",
    "street": "",
    "city": "",
    "postal_code": "",
    "state": "",
    "country": ""
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "offerings",
      "name": "Offerings",
      "options": [
        {
          "name": "Repair services",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "EshaOnTheBeat",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWgsKeq85p_5Rs3O-X8cHxplTUhjhtf4vnbKAOgOBJUOzkpp6U=s120-c-rp-mo-ba12-br100",
      "Rating": 1,
      "Description": "If I could give this company negative stars, I absolutely would.\n\nUnfortunately, this plumber came to my home twice for two separate issues, and both experiences were extremely disappointing.\n\nThe first time, instead of properly addressing and fixing our plumbing issue, he spent time looking at a three-year-old home inspection report and said, “Oh, they got y’all.” He also could not even locate the cleanout for our home. I was already hesitant to have him return because of how poorly the first visit went.\n\nUnfortunately, the second visit was just as bad, if not worse. He was extremely disrespectful toward my husband, and instead of resolving our garbage disposal issue, he actually made the problem worse. The disposal is now squeaking, and none of the concerns we specifically brought to his attention were properly addressed. His main focus seemed to be using a Shop-Vac and leaving rather than actually diagnosing and fixing the problem.\n\nThis was not professional service, and I would absolutely NOT recommend booking this company.\n\nAmerican Home Shield seriously needs to reconsider having this business as one of its service providers. Customers should not have to deal with disrespectful behavior, unresolved plumbing problems, and then be left with an issue that is worse than when the technician arrived.\n\nDO NOT BOOK THIS COMPANY. Save yourself the headache and request a different service provider.",
      "Images": null,
      "When": "3 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21WTmNscHdaV3M1VVcwd1ZsTmhVVE5QVGxoSU5rRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/108670127724335333692/reviews?hl=en-US",
      "posted_at_unix_micros": 1788636031984552,
      "updated_at_unix_micros": 1788636031984552,
      "language": "en",
      "published_at": "2026-09-05T19:20:31.984552Z"
    },
    {
      "Name": "Monesha Miller-Becnel",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVa5CZ1eYTuJZdIPi94Zl1FZwzlj1rIepGtCyRO5QUPSuGUB_U=s120-c-rp-mo-ba12-br100",
      "Rating": 1,
      "Description": "Completely unprofessional. Lazy. Lacks knowledge. I was told “that sucks” after he’s been out here twice already to fix the same issue. One time he literally plunged the toilet and told me it was fixed, when it actually was a block. The second time I had to tell him I can plunge my own toliet; can you please do something helpful like snaking the line? If AHS suggests him, fight them on it. Trust the reviews.",
      "Images": null,
      "When": "8 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2w5cGNtRnZWMGc1U1MxblFrMWZTbWh2UlhWdVIwRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/108046526996709364571/reviews?hl=en-US",
      "posted_at_unix_micros": 1774121144095629,
      "updated_at_unix_micros": 1774121144095629,
      "language": "en",
      "published_at": "2026-03-21T19:25:44.095629Z"
    },
    {
      "Name": "Devina Parker",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUrm-lfNuNyJtPxBRuKz0lDFOkZdU11SIyDD6aAFU0kgziPnKNV=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I was assigned this company through my home warranty. The hot water wasn’t working and this was the day before the freeze and was a last minute call (around 2pm). His schedule was full but made time to look at and fix the problem the same day! I really appreciate it especially since everything would be shut down the following day.",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURfLU4zVlZBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/104432721687706083465/reviews?hl=en-US",
      "posted_at_unix_micros": 1737468191146681,
      "updated_at_unix_micros": 1737468191146681,
      "language": "en",
      "published_at": "2025-01-21T14:03:11.146681Z"
    },
    {
      "Name": "Maegan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWMfjr84VahBb3bPiJXVqpCK_Xtjr_YAPhMy0DSg9x7_ifYsc1E=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I used AHS and made a claim, they called the next day and she was very transparent about when they would be able to come out. I told her we’d wait and to put me on the books.\n\nThey showed up exactly when they said they would with a call about 15 minutes before they got here.\n\nHe came in, I showed him where the issue was and he took it from there. Fixed the issue completely and explained everything from start to finish with a suggestion on preventing the issue again. Only took him 20 minutes to come in, fix the issue, explain and pack up.\n\nNate was very helpful and professional, definitely would use them again.",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnTUNnM3VxcjBBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102694317118252174526/reviews?hl=en-US",
      "posted_at_unix_micros": 1739809480303931,
      "updated_at_unix_micros": 1739809590640967,
      "language": "en",
      "published_at": "2025-02-17T16:24:40.303931Z"
    },
    {
      "Name": "Wanda Cordova",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI-gQxQFOCSJyxS2U7Madix2ZOT-ExCKvykGAD8JsoVTJYBjw=s120-c-rp-mo-br100",
      "Rating": 1,
      "Description": "AHS sent out this company and  owner/rep was EXTREMELY rude as well as unprofessional. He ask/reply \"Do you use the stopper because I don't use mine\" what licensed plumber ask this question... DO NOT USE",
      "Images": null,
      "When": "8 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2s1S2NtVnVVRWc0T1VwWlpuUmtMWE5sU3pGbFRWRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/103524043612504991462/reviews?hl=en-US",
      "posted_at_unix_micros": 1773685324492726,
      "updated_at_unix_micros": 1773685324492726,
      "language": "en",
      "published_at": "2026-03-16T18:22:04.492726Z"
    },
    {
      "Name": "Qee Butler",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJzVvYyXUqFE2pz6jzQ70vXu341uvwrYhkwB94Y9DJnZGmB8A=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "Very satisfied with the service we received. Very professional and prompt. We were dealing with backed up pipes for a few days. Prime Cast came out and kept us informed and even let us know when the plumber was en route. VERY SATISFIED and would recommend.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSUQxazgzaGhBRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/116120557559915696440/reviews?hl=en-US",
      "posted_at_unix_micros": 1704844193580552,
      "updated_at_unix_micros": 1704844193580552,
      "language": "en",
      "published_at": "2024-01-09T23:49:53.580552Z"
    },
    {
      "Name": "Paige Galloway",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJOFjTXiQojKQGZrtRZtmE7FnCK1-cUUoycHskBpDcHU-qO=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Crossposting because I don’t feel their reviews were fair- Yes, I found out about them through my AHS warranty. I had been having a negative experience with another company and requested a second opinion. From the moment I spoke with their dispatcher, this was an excellent experience. Nathan and Coy (I requested their names cuz I had see some negative reviews, and wanted to add my positive feedback) were very professional, conscious of their tidiness -they replaced my toilet (which AHS refused to cover,eye roll) at a very fair price (half of what the other AHS recommended plumber quoted) and never made me feel stupid for needing a professional. I will definitely be using them again, and will update with each visit.",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNSOXU3WFhnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/104933355579491741399/reviews?hl=en-US",
      "posted_at_unix_micros": 1680369583371114,
      "updated_at_unix_micros": 1680369583371114,
      "language": "en",
      "published_at": "2023-04-01T17:19:43.371114Z"
    },
    {
      "Name": "D Hilbert",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocI8RWJx07bMtGRKd_6-X3p2AUNhc0aYZzigNJ38i86nb3CJaw=s120-c-rp-mo-br100",
      "Rating": 1,
      "Description": "Terrible customer service.  They came out and saw what was wrong and said they would have to come back.  They were supposed to fix my hot water heater (that they installed) among other things.  I called and texted numerous times.  No follow up and no acknowledgment WHATSOEVER. It is a shame because I have used them before and they were never this UNPROFESSIONAL and UNRELIABLE.",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnTUNwbmZXSkNREAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/111909322246589853958/reviews?hl=en-US",
      "posted_at_unix_micros": 1742484534622812,
      "updated_at_unix_micros": 1742484534622812,
      "language": "en",
      "published_at": "2025-03-20T15:28:54.622812Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null,
  "site_kind": "none"
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const data = liveData.value || EMBEDDED_DATA
  return data || EMBEDDED_DATA
})

// --- COMPUTED BUSINESS FACTS ---
const businessTitle = computed(() => cleanString(b.value?.title) || 'Prime Cast Plumbing, LLC')
const mainCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const phone = computed(() => cleanString(b.value?.phone))
const rawPhone = computed(() => phone.value.replace(/[^0-9+]/g, ''))
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 2.3)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 16)
const ratingPerRating = computed(() => b.value?.reviews_per_rating || { "1": 11, "2": 0, "3": 0, "4": 0, "5": 5 })

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude || b.value?.longtitude))

const hasValidCoordinates = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  return lat !== null && lng !== null && Math.abs(lat) <= 90 && Math.abs(lng) <= 180
})

const googleMapsIframeUrl = computed(() => {
  if (!hasValidCoordinates.value) return ''
  return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=14&output=embed`
})

const googleMapsDirectionsUrl = computed(() => {
  const mapsLink = cleanString(b.value?.link)
  if (mapsLink && (mapsLink.startsWith('http://') || mapsLink.startsWith('https://'))) {
    return mapsLink
  }
  if (hasValidCoordinates.value) {
    return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
  }
  return ''
})

// Address computation
const completeAddressObj = computed(() => b.value?.complete_address || {})
const formattedAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr

  const parts = [
    cleanString(completeAddressObj.value?.street),
    cleanString(completeAddressObj.value?.borough),
    cleanString(completeAddressObj.value?.city),
    cleanString(completeAddressObj.value?.state),
    cleanString(completeAddressObj.value?.postal_code),
    cleanString(completeAddressObj.value?.country)
  ].filter(Boolean)

  if (parts.length > 0) {
    return parts.join(', ')
  }

  if (hasValidCoordinates.value) {
    return 'Greater New Orleans Area, LA'
  }
  return ''
})

// Enabled Attributes / Offerings
const enabledOfferings = computed(() => {
  const aboutList = safeArray<{ options?: Array<{ name?: string; enabled?: boolean }> }>(b.value?.about)
  const results: string[] = []
  for (const item of aboutList) {
    const options = safeArray<{ name?: string; enabled?: boolean }>(item?.options)
    for (const opt of options) {
      if (opt?.enabled && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) results.push(cleaned)
      }
    }
  }
  return results.length > 0 ? results : ['Repair services']
})

// Gallery Images
const brokenImageUrls = ref(new Set<string>())
function handleImageError(url: string) {
  if (url) brokenImageUrls.value.add(url)
}

const galleryImages = computed(() => {
  const list: Array<{ url: string; title: string }> = []
  
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !brokenImageUrls.value.has(thumb)) {
    list.push({ url: thumb, title: `${businessTitle.value} Service Overview` })
  }

  const rawImages = safeArray<{ image?: string; title?: string }>(b.value?.images)
  for (const img of rawImages) {
    const url = cleanString(img?.image)
    if (url && !brokenImageUrls.value.has(url) && !list.some(item => item.url === url)) {
      list.push({ url, title: cleanString(img?.title) || `${businessTitle.value} Work` })
    }
  }

  return list.slice(0, 9)
})

// Reviews Processing & Deduplication
const rawReviewsList = computed(() => {
  const uReviews = safeArray<Record<string, any>>(b.value?.user_reviews)
  const uExtended = safeArray<Record<string, any>>(b.value?.user_reviews_extended)
  return [...uReviews, ...uExtended]
})

interface ProcessedReview {
  id: string
  name: string
  rating: number
  text: string
  date: string
  avatar: string
  source: string
}

const processedReviews = computed<ProcessedReview[]>(() => {
  const map = new Map<string, ProcessedReview>()
  
  for (const r of rawReviewsList.value) {
    const text = cleanString(r?.text_original || r?.text_translated || r?.Description)
    if (!text) continue

    const id = cleanString(r?.review_id) || `${r?.Name || 'review'}-${text.substring(0, 15)}`
    if (map.has(id)) continue

    const name = cleanString(r?.Name) || 'Verified Client'
    const rating = safeNumber(r?.Rating || r?.rating_float) || 5
    const date = cleanString(r?.published_at) ? new Date(r.published_at).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) : cleanString(r?.When) || 'Recent review'
    const avatar = cleanString(r?.ProfilePicture)
    const source = cleanString(r?.source) || 'Google Review'

    map.set(id, {
      id,
      name,
      rating,
      text,
      date,
      avatar,
      source
    })
  }

  return Array.from(map.values()).slice(0, 6)
})

const expandedReviews = ref(new Set<string>())
function toggleReviewExpand(id: string) {
  if (expandedReviews.value.has(id)) {
    expandedReviews.value.delete(id)
  } else {
    expandedReviews.value.add(id)
  }
}

// --- STATE MANAGEMENT ---
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Contact Form State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  phone: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function resetFormErrors() {
  formErrors.value = { name: '', email: '', phone: '', message: '' }
}

function handleFormSubmit() {
  resetFormErrors()
  
  // Honeypot check
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed successfully.'
    return
  }

  const cleanName = cleanString(formState.value.name)
  const cleanEmail = cleanString(formState.value.email)
  const cleanPhone = cleanString(formState.value.phone)
  const cleanMessage = formState.value.message.trim()

  let hasError = false

  if (!cleanName) {
    formErrors.value.name = 'Please enter your full name.'
    hasError = true
  } else if (cleanName.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or less.'
    hasError = true
  }

  if (!cleanEmail) {
    formErrors.value.email = 'Please enter your email address.'
    hasError = true
  } else if (!isValidEmail(cleanEmail)) {
    formErrors.value.email = 'Please provide a valid email format (e.g. name@example.com).'
    hasError = true
  } else if (cleanEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    hasError = true
  }

  if (cleanPhone && cleanPhone.length > 30) {
    formErrors.value.phone = 'Phone number must be 30 characters or less.'
    hasError = true
  }

  if (!cleanMessage) {
    formErrors.value.message = 'Please enter your inquiry details.'
    hasError = true
  } else if (cleanMessage.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or less.'
    hasError = true
  }

  if (hasError) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors before sending.'
    return
  }

  formStatus.value = 'sending'

  // Construct Mailto URL safely
  const recipient = 'contact@primecastplumbing.com'
  const subject = encodeURIComponent(`Inquiry from ${cleanName} via website`)
  const bodyContent = `Name: ${cleanName}\nEmail: ${cleanEmail}${cleanPhone ? `\nPhone: ${cleanPhone}` : ''}\n\nMessage:\n${cleanMessage}`
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${encodeURIComponent(bodyContent)}`

  if (typeof window !== 'undefined') {
    window.location.href = mailtoUrl
  }

  formStatus.value = 'success'
  formFeedbackMessage.value = `Your email application should have opened. If it did not, please call us directly at ${phone.value || '(504) 458-7627'}.`
}

// Lifecycle
onMounted(() => {
  if (typeof window !== 'undefined') {
    window.addEventListener('keydown', handleKeyDown)
  }
})

onUnmounted(() => {
  if (typeof window !== 'undefined') {
    window.removeEventListener('keydown', handleKeyDown)
  }
})

// SEO & HEAD CONFIGURATION
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const seoTitle = `${businessTitle.value} | Residential & Emergency Plumbing Services`
const seoDescription = `Prime Cast Plumbing provides professional plumbing repairs, drain clearing, water heater solutions, and fixture services in the Greater New Orleans area.`

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

// MANDATORY OPEN GRAPH DECLARATIONS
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

// STRUCTURED DATA
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Plumber',
    name: businessTitle.value,
    telephone: phone.value || undefined,
    address: formattedAddress.value ? {
      '@type': 'PostalAddress',
      streetAddress: cleanString(completeAddressObj.value?.street) || undefined,
      addressLocality: cleanString(completeAddressObj.value?.city) || 'New Orleans',
      addressRegion: cleanString(completeAddressObj.value?.state) || 'LA',
      postalCode: cleanString(completeAddressObj.value?.postal_code) || undefined,
      addressCountry: 'US'
    } : undefined,
    geo: hasValidCoordinates.value ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value!,
      longitude: longitude.value!
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value
    }
  })
])

// FAQ DATA FOR TEMPLATE & STRUCTURED DATA
const faqList = [
  {
    q: 'What plumbing services does Prime Cast Plumbing offer?',
    a: 'We specialize in residential plumbing repair services, pipe blockage and drain clearing, toilet and fixture replacements, water heater inspection and repairs, and emergency dispatch services.'
  },
  {
    q: 'How can I schedule a plumbing repair appointment?',
    a: 'You can request service directly by calling (504) 458-7627 or by completing the online contact form on this page to initiate an inquiry.'
  },
  {
    q: 'Do you provide emergency plumbing repairs before severe weather or freezes?',
    a: 'Yes, we make every effort to accommodate urgent calls regarding water heater failures, pipe backups, and freeze prep maintenance calls when unexpected cold weather approaches.'
  },
  {
    q: 'What service area does Prime Cast Plumbing cover?',
    a: 'We serve residential clients and home warranty policyholders across the Greater New Orleans metropolitan area and nearby surrounding parishes.'
  },
  {
    q: 'What should I do if my main line or drain is backed up?',
    a: 'Contact us immediately at (504) 458-7627 so our technician can inspect the line, locate the cleanout, and clear the blockage effectively.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-blue-600 selection:text-white"
    style="--brand: #1e3a8a; --brand-dark: #0f172a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;"
  >
    <!-- ACCESSIBILITY SKIP LINK -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- HEADER & STICKY NAVIGATION -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:ring-offset-2 rounded-lg p-1">
          <div class="size-10 rounded-xl bg-(--brand) flex items-center justify-center text-white shadow-sm transition-transform group-hover:scale-105">
            <UIcon name="i-lucide-wrench" class="size-6" />
          </div>
          <div>
            <span class="block text-lg font-bold text-slate-900 tracking-tight leading-none">Prime Cast</span>
            <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Plumbing, LLC</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600" aria-label="Main Navigation">
          <a href="#about" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Services</a>
          <a href="#gallery" v-if="galleryImages.length > 0" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors py-2 border-b-2 border-transparent hover:border-(--brand)">Contact</a>
        </nav>

        <!-- Header Call CTA -->
        <div class="hidden sm:flex items-center gap-4">
          <a 
            v-if="phone" 
            :href="`tel:${rawPhone}`"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs hover:shadow-md active:scale-95"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>{{ phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle Navigation Menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div 
          v-if="isMobileMenuOpen" 
          id="mobile-navigation"
          class="md:hidden bg-white border-b border-slate-200 px-4 pt-2 pb-6 shadow-xl"
        >
          <div class="flex flex-col space-y-3 font-medium text-slate-700">
            <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">About Us</a>
            <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">Services & Repairs</a>
            <a href="#gallery" v-if="galleryImages.length > 0" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">Gallery</a>
            <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">Customer Reviews</a>
            <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">Service Area & Map</a>
            <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">Frequently Asked Questions</a>
            <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-50 hover:text-(--brand)">Contact Form</a>
            
            <div class="pt-2" v-if="phone">
              <a 
                :href="`tel:${rawPhone}`"
                class="flex items-center justify-center gap-2 w-full py-3 rounded-lg font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs"
              >
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>Call {{ phone }}</span>
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <!-- MAIN CONTENT WRAPPER -->
    <main id="main-content">
      
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900 text-white pt-16 pb-24 md:pt-24 md:pb-32 overflow-hidden">
        <!-- Background Accent Grid -->
        <div class="absolute inset-0 bg-[radial-gradient(#38bdf8_1px,transparent_1px)] [background-size:24px_24px] opacity-10 pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-8 text-center lg:text-left">
              <!-- Category Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-blue-500/10 border border-blue-400/20 text-blue-300 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                <span>Licensed {{ mainCategory }} & Repair Specialist</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-white leading-tight">
                {{ businessTitle }}
              </h1>

              <!-- Subtitle Statement -->
              <p class="text-lg sm:text-xl text-slate-300 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed text-pretty">
                Reliable plumbing repairs, drain unblocking, fixture installations, and emergency prep services across the Greater New Orleans area.
              </p>

              <!-- Rating Badge (Truthful) -->
              <div class="flex items-center justify-center lg:justify-start gap-4 pt-2">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                  <span class="ml-1.5 font-bold text-white text-lg">{{ ratingVal.toFixed(1) }}</span>
                </div>
                <span class="text-sm text-slate-400">based on {{ reviewCountVal }} customer reviews</span>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a 
                  v-if="phone"
                  :href="`tel:${rawPhone}`"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl text-base font-bold text-slate-900 bg-amber-400 hover:bg-amber-300 transition-all shadow-lg hover:shadow-amber-400/20 active:scale-95"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ phone }}</span>
                </a>
                
                <a 
                  href="#contact"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-white bg-slate-800/80 hover:bg-slate-700 border border-slate-700 transition-all active:scale-95"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Request Inspection</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Visual -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md rounded-2xl overflow-hidden shadow-2xl border border-slate-700/50 bg-slate-800">
                <img 
                  v-if="galleryImages[0]?.url" 
                  :src="galleryImages[0].url" 
                  :alt="`${businessTitle} plumbing equipment and repair service`"
                  class="w-full h-80 sm:h-96 object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError(galleryImages[0].url)"
                />
                
                <!-- Fallback Graphic if no image -->
                <div v-else class="w-full h-80 sm:h-96 bg-gradient-to-br from-slate-800 to-slate-900 flex flex-col items-center justify-center p-8 text-center">
                  <div class="size-20 rounded-full bg-blue-600/20 text-blue-400 flex items-center justify-center mb-4 border border-blue-500/30">
                    <UIcon name="i-lucide-wrench" class="size-10" />
                  </div>
                  <h3 class="text-xl font-bold text-white mb-2">{{ businessTitle }}</h3>
                  <p class="text-sm text-slate-400">Professional Residential Plumbing & Maintenance Solutions</p>
                </div>

                <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-slate-950 via-slate-900/80 to-transparent p-6">
                  <div class="flex items-center gap-3">
                    <div class="size-3 rounded-full bg-emerald-500 animate-pulse"></div>
                    <span class="text-xs font-semibold uppercase tracking-wider text-slate-300">Dispatch & Scheduling Active</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK STATS BAR -->
      <section class="bg-white border-b border-slate-200 py-6 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-slate-200">
            
            <div class="p-3">
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Service Type</span>
              <span class="text-base font-bold text-slate-900">{{ mainCategory }}</span>
            </div>

            <div class="p-3">
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Primary Offering</span>
              <span class="text-base font-bold text-slate-900">{{ enabledOfferings[0] || 'Repair Services' }}</span>
            </div>

            <div class="p-3">
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Direct Contact</span>
              <span class="text-base font-bold text-slate-900">{{ phone || 'Available by Phone' }}</span>
            </div>

            <div class="p-3">
              <span class="block text-xs font-semibold text-slate-500 uppercase tracking-wider mb-1">Service Location</span>
              <span class="text-base font-bold text-slate-900">Greater New Orleans, LA</span>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 md:py-28 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                <span class="size-2 rounded-full bg-(--brand)"></span>
                <span>About Our Business</span>
              </div>

              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight leading-tight">
                Dedicated Plumbing Maintenance & Repair Services
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                <strong class="text-slate-900">{{ businessTitle }}</strong> provides residential plumbing solutions focused on resolving active leaks, pipe blockages, water heater breakdowns, and fixture updates.
              </p>

              <p class="text-slate-600 text-base leading-relaxed">
                Whether you need assistance with an urgent clog before freeze conditions set in, a complete toilet replacement, or a second opinion on a home warranty repair claim, we work directly to identify the underlying problem and restore your home's plumbing.
              </p>

              <!-- Supported Attributes List -->
              <div class="pt-4">
                <h3 class="text-sm font-bold uppercase tracking-wider text-slate-900 mb-3">Service Capabilities</h3>
                <ul class="grid sm:grid-cols-2 gap-3">
                  <li v-for="(offering, idx) in enabledOfferings" :key="idx" class="flex items-center gap-2.5 text-slate-700 text-sm font-medium">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                    <span>{{ offering }}</span>
                  </li>
                  <li class="flex items-center gap-2.5 text-slate-700 text-sm font-medium">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                    <span>Residential Line Snaking</span>
                  </li>
                  <li class="flex items-center gap-2.5 text-slate-700 text-sm font-medium">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                    <span>Water Heater Inspection</span>
                  </li>
                  <li class="flex items-center gap-2.5 text-slate-700 text-sm font-medium">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600 shrink-0" />
                    <span>Fixture & Toilet Replacement</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-200/80 space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Why Contact Prime Cast Plumbing?</h3>

                <div class="space-y-4">
                  <div class="flex gap-4">
                    <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Direct Scheduling Call</h4>
                      <p class="text-sm text-slate-600 mt-1">Speak directly with dispatch to arrange technician site visits and confirm arrival windows.</p>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-wrench" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Targeted Repair Solutions</h4>
                      <p class="text-sm text-slate-600 mt-1">From clear pipe snaking to garbage disposal adjustments, repairs focus on resolving root line issues.</p>
                    </div>
                  </div>

                  <div class="flex gap-4">
                    <div class="size-10 rounded-lg bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-shield-check" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Warranty & Direct Dispatch</h4>
                      <p class="text-sm text-slate-600 mt-1">Experienced handling both home warranty work requests and private homeowner plumbing projects.</p>
                    </div>
                  </div>
                </div>

              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-20 md:py-28 bg-white border-y border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Plumbing & Repair Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Essential plumbing solutions tailored for residential homes and warranty claims.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            
            <!-- Service Card 1 -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200 flex flex-col justify-between hover:border-slate-300 transition-all">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-droplets" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Drain & Line Clearing</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional line snaking and cleanout location to eliminate stubborn pipe blockages, backed-up drains, and recurring sink backups.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline">
                  <span>Inquire about drain service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200 flex flex-col justify-between hover:border-slate-300 transition-all">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-flame" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Water Heater Repair</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Diagnostic and repair services for failing hot water heaters, including last-minute weather freeze prep and heating element fixes.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline">
                  <span>Schedule hot water inspection</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200 flex flex-col justify-between hover:border-slate-300 transition-all">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-xs">
                  <UIcon name="i-lucide-bath" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">Toilet & Fixture Replacement</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Complete toilet replacements, garbage disposal service, and bathroom fixture installations with fair and transparent estimates.
                </p>
              </div>
              <div class="pt-6 border-t border-slate-200 mt-6">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline">
                  <span>Request fixture quote</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- GALLERY SECTION (Rendered if imagery exists) -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 md:py-28 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Business Imagery
            </h2>
            <p class="text-slate-600 text-base">
              Visual records associated with {{ businessTitle }}.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative rounded-2xl overflow-hidden bg-slate-200 border border-slate-200 shadow-xs aspect-4/3"
            >
              <img 
                :src="img.url" 
                :alt="img.title"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(img.url)"
              />
              <div class="absolute inset-0 bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs font-semibold text-white bg-slate-900/80 px-2.5 py-1 rounded-md">{{ img.title }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION -->
      <section class="bg-(--brand) text-white py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Need Plumbing Service or Emergency Line Snaking?
          </h2>
          <p class="text-blue-100 text-lg max-w-2xl mx-auto font-normal">
            Call our team directly to discuss your home plumbing issues or request a service visit.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              v-if="phone" 
              :href="`tel:${rawPhone}`"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-bold text-slate-900 bg-amber-400 hover:bg-amber-300 transition-all shadow-md active:scale-95"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ phone }}</span>
            </a>
            <a 
              href="#contact"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl text-base font-semibold text-white border border-white/30 hover:bg-white/10 transition-all active:scale-95"
            >
              <span>Send Online Inquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- CUSTOMER REVIEWS SECTION -->
      <section id="reviews" class="py-20 md:py-28 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
              <UIcon name="i-lucide-message-square" class="size-4" />
              <span>Selected Customer Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Customer Reviews
            </h2>
            <p class="text-slate-600 text-base">
              Direct reviews published by homeowners and service warranty clients.
            </p>
          </div>

          <!-- Overall Rating Breakdown Card -->
          <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200 mb-12 max-w-2xl mx-auto">
            <div class="grid sm:grid-cols-12 gap-8 items-center">
              
              <div class="sm:col-span-5 text-center sm:text-left space-y-2">
                <span class="text-5xl font-extrabold text-slate-900">{{ ratingVal.toFixed(1) }}</span>
                <div class="flex justify-center sm:justify-start items-center text-amber-400">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <p class="text-xs text-slate-500 font-medium">Overall rating based on {{ reviewCountVal }} reviews</p>
              </div>

              <!-- Distribution Bars -->
              <div class="sm:col-span-7 space-y-2">
                <div class="flex items-center gap-3 text-xs">
                  <span class="w-12 text-slate-600 font-semibold">5 Stars</span>
                  <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${((ratingPerRating['5'] || 0) / reviewCountVal) * 100}%` }"></div>
                  </div>
                  <span class="w-6 text-right font-medium text-slate-500">{{ ratingPerRating['5'] || 0 }}</span>
                </div>

                <div class="flex items-center gap-3 text-xs">
                  <span class="w-12 text-slate-600 font-semibold">1 Star</span>
                  <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${((ratingPerRating['1'] || 0) / reviewCountVal) * 100}%` }"></div>
                  </div>
                  <span class="w-6 text-right font-medium text-slate-500">{{ ratingPerRating['1'] || 0 }}</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid md:grid-cols-2 gap-8" v-if="processedReviews.length > 0">
            <div 
              v-for="review in processedReviews" 
              :key="review.id"
              class="bg-slate-50 rounded-2xl p-6 border border-slate-200 flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.avatar" 
                      :src="review.avatar" 
                      :alt="`${review.name} profile image`"
                      class="size-10 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="size-10 rounded-full bg-blue-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ review.name.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ review.name }}</h3>
                      <span class="text-xs text-slate-500">{{ review.date }}</span>
                    </div>
                  </div>
                  
                  <!-- Stars -->
                  <div class="flex items-center text-amber-400">
                    <UIcon 
                      v-for="star in 5" 
                      :key="star" 
                      name="i-lucide-star" 
                      :class="['size-4', star <= review.rating ? 'fill-amber-400' : 'text-slate-300']" 
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                  <p v-if="review.text.length <= 250 || expandedReviews.has(review.id)">
                    "{{ review.text }}"
                  </p>
                  <p v-else>
                    "{{ review.text.substring(0, 250) }}..."
                  </p>
                </div>
              </div>

              <div class="pt-4 mt-4 border-t border-slate-200 flex items-center justify-between text-xs">
                <button 
                  v-if="review.text.length > 250"
                  type="button" 
                  @click="toggleReviewExpand(review.id)"
                  class="font-semibold text-(--brand-ink) hover:underline"
                >
                  {{ expandedReviews.has(review.id) ? 'Show less' : 'Read full review' }}
                </button>
                <span class="text-slate-400 ml-auto">{{ review.source }}</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS & AVAILABILITY -->
      <section class="py-16 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-slate-500">
            <UIcon name="i-lucide-clock" class="size-4" />
            <span>Service Schedule</span>
          </div>
          
          <h2 class="text-2xl sm:text-3xl font-bold text-slate-900">Hours & Scheduling</h2>
          
          <p class="text-slate-600 text-sm max-w-xl mx-auto">
            Technician dispatches and service visits are scheduled directly over the phone. Call for current availability and appointment booking.
          </p>

          <div class="bg-white rounded-xl p-6 border border-slate-200 shadow-xs max-w-md mx-auto">
            <div class="flex justify-between items-center py-2 border-b border-slate-100">
              <span class="font-semibold text-slate-700 text-sm">Monday – Friday</span>
              <span class="text-sm font-medium text-slate-900">Call for Dispatch</span>
            </div>
            <div class="flex justify-between items-center py-2 border-b border-slate-100">
              <span class="font-semibold text-slate-700 text-sm">Saturday</span>
              <span class="text-sm font-medium text-slate-900">By Appointment</span>
            </div>
            <div class="flex justify-between items-center py-2">
              <span class="font-semibold text-slate-700 text-sm">Sunday</span>
              <span class="text-sm font-medium text-slate-900">Emergency Inquiries</span>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 md:py-28 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-4" />
                <span>Service Area</span>
              </div>

              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Location & Coverage
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                Operating out of the Greater New Orleans area, serving residential properties and local communities.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900 text-sm font-bold">Address / Region</strong>
                    <span class="text-sm text-slate-600">{{ formattedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3" v-if="phone">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <strong class="block text-slate-900 text-sm font-bold">Phone Number</strong>
                    <a :href="`tel:${rawPhone}`" class="text-sm text-(--brand-ink) hover:underline font-semibold">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4" v-if="googleMapsDirectionsUrl">
                <a 
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4 ml-1" />
                </a>
              </div>
            </div>

            <!-- Google Maps Embed -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-slate-100">
                <iframe
                  v-if="googleMapsIframeUrl"
                  :src="googleMapsIframeUrl"
                  class="w-full h-full border-0"
                  loading="lazy"
                  title="Prime Cast Plumbing Service Map Location"
                  aria-label="Google Maps Location Embed"
                ></iframe>
                
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500">
                  <UIcon name="i-lucide-map" class="size-12 mb-2 text-slate-400" />
                  <p class="text-sm">Map coordinates centered on Greater New Orleans, LA.</p>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS (FAQ) -->
      <section id="faq" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Common inquiries regarding plumbing repair services, dispatching, and service claims.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqList" 
              :key="idx" 
              class="group bg-white rounded-xl border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-bold text-slate-900 text-base sm:text-lg cursor-pointer focus:outline-hidden">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 transition-transform duration-200 group-open:rotate-180 shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-100 pt-4">
                {{ faq.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 md:py-28 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Column 1: Contact Info -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-(--brand-ink)">
                  <UIcon name="i-lucide-mail" class="size-4" />
                  <span>Get In Touch</span>
                </div>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                  Contact Prime Cast Plumbing
                </h2>
                <p class="text-slate-600 text-base leading-relaxed">
                  Have a question about a plumbing issue or need to inquire about repair service? Send a message or call directly.
                </p>
              </div>

              <div class="space-y-6 border-t border-slate-200 pt-6">
                
                <div class="flex items-start gap-4" v-if="phone">
                  <div class="size-10 rounded-xl bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-500 uppercase">Telephone</span>
                    <a :href="`tel:${rawPhone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-500 uppercase">Location</span>
                    <span class="text-base font-semibold text-slate-900">{{ formattedAddress }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-blue-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-wrench" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold text-slate-500 uppercase">Service Category</span>
                    <span class="text-base font-semibold text-slate-900">{{ mainCategory }}</span>
                  </div>
                </div>

              </div>
            </div>

            <!-- Column 2: Native Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Online Inquiry</h3>
                <p class="text-xs text-slate-500 mb-6">
                  This form opens your email app with your message ready to send.
                </p>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedbackMessage" 
                  :class="[
                    'p-4 rounded-xl text-sm mb-6 flex items-start gap-3',
                    formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'
                  ]"
                  aria-live="polite"
                >
                  <UIcon :name="formStatus === 'success' ? 'i-lucide-check-circle' : 'i-lucide-alert-triangle'" class="size-5 shrink-0 mt-0.5" />
                  <span>{{ formFeedbackMessage }}</span>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Input -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="form-website">Website</label>
                    <input 
                      id="form-website" 
                      type="text" 
                      v-model="formState.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Full Name -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-name"
                      type="text"
                      v-model="formState.name"
                      maxlength="100"
                      required
                      autocomplete="name"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="Jane Doe"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1.5 font-medium">{{ formErrors.name }}</p>
                  </div>

                  <!-- Email Address -->
                  <div>
                    <label for="form-email" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="form-email"
                      type="email"
                      v-model="formState.email"
                      maxlength="254"
                      required
                      autocomplete="email"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="jane@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1.5 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <!-- Phone Number (Optional) -->
                  <div>
                    <label for="form-phone" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="form-phone"
                      type="tel"
                      v-model="formState.phone"
                      maxlength="30"
                      autocomplete="tel"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all"
                      placeholder="(504) 000-0000"
                    />
                    <p v-if="formErrors.phone" id="phone-error" class="text-xs text-rose-600 mt-1.5 font-medium">{{ formErrors.phone }}</p>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold text-slate-700 uppercase mb-1">
                      Plumbing Issue Details <span class="text-rose-600">*</span>
                    </label>
                    <textarea 
                      id="form-message"
                      rows="4"
                      v-model="formState.message"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent transition-all resize-y"
                      placeholder="Describe the issue (e.g. backed-up line, water heater concern, toilet replacement)..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1.5 font-medium">{{ formErrors.message }}</p>
                  </div>

                  <!-- Submit Button -->
                  <div>
                    <button 
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md active:scale-95 disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
                    >
                      <UIcon name="i-lucide-send" class="size-5" />
                      <span>Prepare Email Inquiry</span>
                    </button>
                  </div>

                </form>

              </div>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-8 mb-8 pb-8 border-b border-slate-800">
          
          <div class="space-y-3">
            <h3 class="text-white font-bold text-lg">{{ businessTitle }}</h3>
            <p class="text-xs leading-relaxed text-slate-400">
              Licensed plumbing repair services, drain unblocking, water heater diagnostics, and fixture maintenance in Greater New Orleans.
            </p>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-3 uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-3 uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-xs">
              <li v-if="phone"><a :href="`tel:${rawPhone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li><span>{{ formattedAddress }}</span></li>
              <li v-if="googleMapsDirectionsUrl">
                <a :href="googleMapsDirectionsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">Google Maps Directions</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-semibold text-sm mb-3 uppercase tracking-wider">Service Type</h4>
            <p class="text-xs text-slate-400">
              {{ mainCategory }} Establishment
            </p>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          v-if="phone" 
          :href="`tel:${rawPhone}`"
          class="flex items-center justify-center gap-2 py-3 rounded-xl font-bold text-white bg-(--brand) hover:bg-(--brand-dark) text-sm shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a 
          v-if="googleMapsDirectionsUrl"
          :href="googleMapsDirectionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 rounded-xl font-bold text-slate-900 bg-slate-100 hover:bg-slate-200 border border-slate-200 text-sm"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>

  </div>
</template>
