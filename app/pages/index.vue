<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * TECHNICAL CONFIGURATION
 */
definePageMeta({
  colorMode: 'light'
})

// Data Fetching from the explicitly permitted endpoint
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Static fallback data provided by prompt for resilience
const staticData = {
  "longitude": -119.7186402,
  "title": "Caliber Contracting Services, Inc",
  "category": "General contractor",
  "address": "5191 E Dakota Ave, Fresno, CA 93727",
  "phone": "(559) 330-6300",
  "review_count": 1,
  "review_rating": 4,
  "timezone": "America/Los_Angeles",
  "thumbnail": "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=ubjnUcJwTrIX0cv3drLQBQ&cb_client=search.gws-prod.grass&w=408&h=240&yaw=90.13304&pitch=0&thumbfov=100",
  "complete_address": {
    "street": "5191 E Dakota Ave",
    "city": "Fresno",
    "postal_code": "93727",
    "state": "California",
    "country": "US"
  },
  "about": [
    {
      "id": "accessibility",
      "name": "Accessibility",
      "options": [
        { "name": "Wheelchair accessible entrance", "enabled": true },
        { "name": "Wheelchair accessible parking lot", "enabled": true }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "B Casillas",
      "Rating": 4,
      "published_at": "2024-10-23T13:07:14.926808Z",
      "text_original": ""
    }
  ]
}

// Single source of truth for business data
const b = computed(() => live.value || staticData)

/**
 * UTILITIES & NORMALIZATION
 */
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const result = val.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function formatPhone(phone: string) {
  return phone.replace(/[^\d+]/g, '')
}

/**
 * STATE MANAGEMENT
 */
const isMounted = ref(false)
const mobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  isMounted.value = true
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]

  // Handle Escape to close menu
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape' && mobileMenuOpen.value) {
      mobileMenuOpen.value = false
    }
  })
})

const toggleMenu = () => { mobileMenuOpen.value = !mobileMenuOpen.value }
const closeMenu = () => { mobileMenuOpen.value = false }

/**
 * SEO & METADATA
 */
const businessName = cleanString(b.value?.title) || 'Caliber Contracting Services, Inc'
const category = cleanString(b.value?.category) || 'General Contractor'
const city = cleanString(b.value?.complete_address?.city) || 'Fresno'

useSeoMeta({
  title: `${businessName} | Professional ${category} in ${city}`,
  description: `Top-rated ${category} serving ${city}, CA. Specialized in high-quality contracting services, accessibility-focused solutions, and professional project management.`,
  ogTitle: `${businessName} | ${category} in ${city}`,
  ogDescription: `Contact Caliber Contracting Services, Inc for professional general contracting in ${city}. Quality workmanship and reliable service.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Mandatory Open Graph Image Declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    image: b.value?.thumbnail
  })
])

/**
 * CONTACT FORM LOGIC
 */
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleFormSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!form.value.name.trim() || !form.value.email.trim() || !form.value.message.trim()) {
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'calibercontracting@example.com'}?subject=${subject}&body=${body}`
  
  // Delivery
  window.location.href = mailtoUrl
  
  // We cannot confirm actual delivery, so we inform the user
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

/**
 * COMPUTED SECTIONS DATA
 */
const accessibilityOptions = computed(() => {
  const group = safeArray(b.value?.about).find(g => g.id === 'accessibility')
  return safeArray(group?.options).filter(o => o.enabled)
})

const hasReviews = computed(() => safeArray(b.value?.user_reviews).length > 0)
const reviews = computed(() => safeArray(b.value?.user_reviews).slice(0, 6))

const navLinks = computed(() => [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews', show: hasReviews.value },
  { name: 'Contact', href: '#contact' }
].filter(link => link.show !== false))

// Hero stock image choice (Structural/Construction feel)
const heroImage = "https://images.unsplash.com/photo-1541888946425-d81bb19480c5?auto=format&fit=crop&q=80&w=1200"
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
    :style="{ 
      '--brand': '#1e40af', 
      '--brand-dark': '#1e3a8a', 
      '--brand-soft': '#eff6ff', 
      '--brand-ink': '#1e40af' 
    }">
    
    <!-- SKIP LINK -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-md focus:rounded-md">
      Skip to content
    </a>

    <!-- HEADER -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-100 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- LOGO -->
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900">
              <span class="text-(--brand-ink)">CALIBER</span>
              <span class="hidden sm:inline"> CONTRACTING</span>
            </span>
          </div>

          <!-- DESKTOP NAV -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
               class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
              {{ link.name }}
            </a>
          </nav>

          <!-- DESKTOP CTA -->
          <div class="hidden md:flex items-center space-x-4">
            <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
               class="inline-flex items-center px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold shadow-sm hover:bg-(--brand-dark) transition-all active:scale-95">
              <UIcon name="i-lucide-phone" class="mr-2 size-4" />
              {{ b.phone }}
            </a>
          </div>

          <!-- MOBILE MENU BUTTON -->
          <div class="md:hidden flex items-center">
            <button @click="toggleMenu" type="button" aria-controls="mobile-menu" :aria-expanded="mobileMenuOpen"
                    class="p-2 rounded-md text-slate-600 hover:text-slate-900 focus:outline-hidden">
              <span class="sr-only">Open menu</span>
              <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- MOBILE MENU -->
      <transition enter-active-class="transition duration-150 ease-out" enter-from-class="opacity-0 -translate-y-2" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-100 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
        <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl overflow-hidden">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu"
               class="block px-3 py-4 text-base font-medium text-slate-700 border-b border-slate-50 last:border-0">
              {{ link.name }}
            </a>
            <div class="pt-4">
              <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
                 class="flex items-center justify-center w-full px-5 py-4 rounded-xl bg-(--brand) text-white font-bold shadow-sm">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                Call Now
              </a>
            </div>
          </div>
        </div>
      </transition>
    </header>

    <main id="content">
      <!-- HERO -->
      <section class="relative bg-slate-900 overflow-hidden min-h-[80dvh] flex items-center">
        <div class="absolute inset-0 z-0">
          <img :src="heroImage" alt="Construction project structure" 
               class="w-full h-full object-cover opacity-40" 
               loading="eager" fetchpriority="high" decoding="async" referrerpolicy="no-referrer" />
          <div class="absolute inset-0 bg-linear-to-b from-slate-900/60 via-slate-900/40 to-slate-900/90"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-32">
          <div class="max-w-3xl">
            <UBadge v-if="b?.category" color="primary" variant="soft" class="mb-6 px-3 py-1 text-sm font-semibold tracking-wide uppercase">
              {{ b.category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white tracking-tight leading-[1.1] text-pretty">
              Precision Construction. <br />
              <span class="text-blue-400">Superior Quality.</span>
            </h1>
            <p class="mt-6 text-xl text-slate-300 max-w-2xl text-pretty leading-relaxed">
              {{ businessName }} delivers high-caliber general contracting solutions in {{ city }}. We combine structural expertise with dedicated project management to bring your commercial and residential visions to life.
            </p>
            <div class="mt-10 flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-(--brand) text-white text-lg font-bold shadow-lg hover:bg-(--brand-dark) transition-all active:scale-95 group">
                Start Your Project
                <UIcon name="i-lucide-arrow-right" class="ml-2 size-5 group-hover:translate-x-1 transition-transform" />
              </a>
              <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
                 class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white/10 backdrop-blur-sm text-white text-lg font-bold border border-white/20 hover:bg-white/20 transition-all">
                <UIcon name="i-lucide-phone" class="mr-2 size-5" />
                {{ b.phone }}
              </a>
            </div>
            
            <div v-if="b?.review_rating" class="mt-12 flex items-center">
              <div class="flex items-center">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="[i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-600', 'size-5']" />
              </div>
              <span class="ml-3 text-white font-medium">{{ b.review_rating }} Rating</span>
              <span class="mx-2 text-slate-500">•</span>
              <span class="text-slate-400">{{ b.review_count }} Customer Review</span>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS -->
      <section class="bg-white py-12 border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="flex justify-center mb-3">
                <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand-ink)" />
              </div>
              <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Location</div>
              <div class="mt-1 text-lg font-bold text-slate-900">{{ city }}, CA</div>
            </div>
            <div class="text-center">
              <div class="flex justify-center mb-3">
                <UIcon name="i-lucide-hard-hat" class="size-8 text-(--brand-ink)" />
              </div>
              <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Category</div>
              <div class="mt-1 text-lg font-bold text-slate-900">{{ category }}</div>
            </div>
            <div v-if="accessibilityOptions.length > 0" class="text-center">
              <div class="flex justify-center mb-3">
                <UIcon name="i-lucide-accessibility" class="size-8 text-(--brand-ink)" />
              </div>
              <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Accessibility</div>
              <div class="mt-1 text-lg font-bold text-slate-900">Full Access</div>
            </div>
            <div v-else class="text-center">
              <div class="flex justify-center mb-3">
                <UIcon name="i-lucide-shield-check" class="size-8 text-(--brand-ink)" />
              </div>
              <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Trust</div>
              <div class="mt-1 text-lg font-bold text-slate-900">Verified Pro</div>
            </div>
            <div class="text-center">
              <div class="flex justify-center mb-3">
                <UIcon name="i-lucide-clock" class="size-8 text-(--brand-ink)" />
              </div>
              <div class="text-sm font-semibold text-slate-500 uppercase tracking-wider">Status</div>
              <div class="mt-1 text-lg font-bold text-slate-900">
                <span v-if="isMounted" class="text-emerald-600">Available</span>
                <span v-else>Contractor</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-16">
            <div class="lg:w-1/2">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 tracking-tight">
                Your Trusted Building Partner in Fresno
              </h2>
              <div class="mt-8 space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  At {{ businessName }}, we understand that every construction project is a significant investment. As a premier general contractor based in {{ city }}, we specialize in transforming ideas into functional, beautiful structures.
                </p>
                <p>
                  Our commitment to "Caliber" quality means we don't just finish a job; we ensure every detail meets professional standards. Whether you're looking for commercial renovations, residential improvements, or specialized project management, we bring the right expertise to the table.
                </p>
                <div v-if="accessibilityOptions.length > 0" class="pt-4">
                  <h3 class="font-bold text-slate-900 mb-4">Our Facilities & Values</h3>
                  <ul class="space-y-3">
                    <li v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center text-sm font-medium text-slate-700">
                      <UIcon name="i-lucide-check-circle" class="mr-3 size-5 text-emerald-500" />
                      {{ opt.name }}
                    </li>
                    <li class="flex items-center text-sm font-medium text-slate-700">
                      <UIcon name="i-lucide-check-circle" class="mr-3 size-5 text-emerald-500" />
                      Professional Project Oversight
                    </li>
                  </ul>
                </div>
              </div>
            </div>
            <div class="mt-12 lg:mt-0 lg:w-1/2 relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                <img v-if="b?.thumbnail" :src="b.thumbnail" :alt="businessName" class="w-full h-full object-cover" loading="lazy" decoding="async" referrerpolicy="no-referrer" @error="($event.target as HTMLImageElement).style.display='none'" />
                <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center">
                  <UIcon name="i-lucide-building-2" class="size-20 text-slate-300" />
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl border border-slate-100 hidden md:block">
                <div class="flex items-center space-x-4">
                  <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-hammer" class="size-6" />
                  </div>
                  <div>
                    <div class="text-sm font-bold text-slate-900">Fully Equipped</div>
                    <div class="text-xs text-slate-500">Ready for projects of all sizes</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES -->
      <section id="services" class="py-20 lg:py-32 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 tracking-tight">Our Core Services</h2>
            <p class="mt-4 text-lg text-slate-600">
              We provide comprehensive construction and management services tailored to the specific needs of our clients in the {{ city }} area.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-blue-50 flex items-center justify-center text-blue-600 mb-6">
                <UIcon name="i-lucide-briefcase" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">General Contracting</h3>
              <p class="text-slate-600 leading-relaxed">
                Full-service construction management from groundbreaking to completion. We coordinate all trades, permits, and inspections to ensure a seamless build.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-indigo-50 flex items-center justify-center text-indigo-600 mb-6">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Renovations & Remodels</h3>
              <p class="text-slate-600 leading-relaxed">
                Modernize your existing commercial or residential space. We specialize in high-quality interior and exterior transformations that add value and utility.
              </p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-14 rounded-xl bg-slate-100 flex items-center justify-center text-slate-600 mb-6">
                <UIcon name="i-lucide-clipboard-check" class="size-8" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">Project Management</h3>
              <p class="text-slate-600 leading-relaxed">
                Professional oversight for complex projects. We manage timelines, budgets, and quality control to ensure your construction project stays on track.
              </p>
            </div>
          </div>

          <div class="mt-16 text-center">
            <p class="text-slate-500 italic">Have a specific project in mind? Contact us for a consultation.</p>
          </div>
        </div>
      </section>

      <!-- REVIEWS -->
      <section id="reviews" v-if="hasReviews" class="py-20 lg:py-32 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end md:justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 tracking-tight">Selected Reviews</h2>
              <p class="mt-4 text-lg text-slate-600">What our clients say about our work.</p>
            </div>
            <div class="flex items-center p-4 bg-slate-50 rounded-2xl">
              <div class="text-3xl font-bold text-slate-900 mr-4">{{ b.review_rating }}</div>
              <div>
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         :class="[i <= Math.floor(b.review_rating) ? 'text-amber-400 fill-amber-400' : 'text-slate-300', 'size-4']" />
                </div>
                <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">{{ b.review_count }} Review</div>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-6 rounded-2xl border border-slate-100 shadow-xs flex flex-col">
              <div class="flex items-center mb-4">
                <UAvatar v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" size="sm" />
                <div v-else class="size-8 rounded-full bg-slate-100 flex items-center justify-center text-xs font-bold text-slate-500">
                  {{ review.Name?.[0] || 'U' }}
                </div>
                <div class="ml-3">
                  <div class="text-sm font-bold text-slate-900">{{ review.Name || 'Verified Client' }}</div>
                  <div class="text-xs text-slate-400">{{ review.When || 'Recent' }}</div>
                </div>
              </div>
              <div class="flex mb-3">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       :class="[i <= (review.Rating || 5) ? 'text-amber-400 fill-amber-400' : 'text-slate-200', 'size-3']" />
              </div>
              <p class="text-slate-600 text-sm leading-relaxed grow italic">
                {{ review.text_original || review.Description || 'No detailed text provided, but the client left a positive rating for our contracting services.' }}
              </p>
              <div v-if="review.author_url" class="mt-4 pt-4 border-t border-slate-50">
                <a :href="review.author_url" target="_blank" rel="noopener noreferrer" class="text-xs font-bold text-(--brand-ink) hover:underline flex items-center">
                  View on Google <UIcon name="i-lucide-external-link" class="ml-1 size-3" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT & LOCATION -->
      <section id="contact" class="py-20 lg:py-32 bg-slate-900 text-white scroll-mt-24 relative overflow-hidden">
        <!-- Abstract Decoration -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/4 size-96 rounded-full bg-blue-500/10 blur-3xl"></div>
        <div class="absolute bottom-0 left-0 translate-y-1/2 -translate-x-1/4 size-96 rounded-full bg-indigo-500/10 blur-3xl"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 lg:items-start">
            
            <!-- INFO COLUMN -->
            <div>
              <h2 class="text-3xl md:text-5xl font-extrabold tracking-tight mb-8">Let's Discuss Your Next Build</h2>
              <p class="text-xl text-slate-400 mb-12 max-w-lg leading-relaxed">
                Ready to start your project or need a quote? Reach out to us today. We're here to help you navigate your construction journey in Fresno.
              </p>

              <div class="space-y-8">
                <div class="flex items-start">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                  </div>
                  <div class="ml-6">
                    <h3 class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Call Us</h3>
                    <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" class="text-2xl font-bold hover:text-blue-400 transition-colors">
                      {{ b.phone }}
                    </a>
                    <span v-else class="text-xl">Contact Information Available via Form</span>
                  </div>
                </div>

                <div v-if="b?.address" class="flex items-start">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400" />
                  </div>
                  <div class="ml-6">
                    <h3 class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Our Office</h3>
                    <p class="text-xl font-bold">{{ b.address }}</p>
                    <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank" rel="noopener noreferrer" 
                       class="inline-block mt-2 text-sm font-bold text-blue-400 hover:underline">
                      Get Directions
                    </a>
                  </div>
                </div>

                <div v-if="b?.emails?.[0]" class="flex items-start">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-mail" class="size-6 text-blue-400" />
                  </div>
                  <div class="ml-6">
                    <h3 class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-1">Email Us</h3>
                    <a :href="`mailto:${b.emails[0]}`" class="text-xl font-bold hover:text-blue-400 transition-colors">
                      {{ b.emails[0] }}
                    </a>
                  </div>
                </div>
              </div>

              <!-- MAP PREVIEW (Lazy Load) -->
              <div v-if="b?.latitude && b?.longitude" class="mt-12 rounded-2xl overflow-hidden grayscale opacity-80 hover:grayscale-0 hover:opacity-100 transition-all border border-white/10 h-64">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY_OR_USE_STATIC_MAP_URL_BUT_WE_CANT_SO_WE_USE_SEARCH_PREVIEW&q=${encodeURIComponent(b.address)}&center=${b.latitude},${b.longitude}&zoom=14`"
                  v-if="false"
                ></iframe>
                <!-- Fallback visual since we can't use Embed without keys -->
                <div class="w-full h-full bg-slate-800 flex items-center justify-center relative group">
                  <UIcon name="i-lucide-map" class="size-16 text-slate-600 group-hover:scale-110 transition-transform" />
                  <a :href="b.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.address)}`" 
                     target="_blank" rel="noopener noreferrer" 
                     class="absolute inset-0 flex items-center justify-center bg-slate-900/40 opacity-0 group-hover:opacity-100 transition-opacity">
                    <span class="px-6 py-2 bg-white text-slate-900 font-bold rounded-lg">View Larger Map</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- FORM COLUMN -->
            <div class="bg-white rounded-3xl p-8 lg:p-10 text-slate-900 shadow-2xl">
              <div v-if="formStatus === 'success'" class="py-12 text-center" aria-live="polite">
                <div class="size-20 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10" />
                </div>
                <h3 class="text-2xl font-bold mb-4">Message Prepared</h3>
                <p class="text-slate-600 mb-8 leading-relaxed">
                  Your email application should have opened. If it did not, please send your enquiry directly to <span class="font-bold">{{ b?.emails?.[0] || 'our team' }}</span>.
                </p>
                <UButton color="gray" variant="ghost" @click="formStatus = 'idle'">Send Another Message</UButton>
              </div>

              <form v-else @submit.prevent="handleFormSubmit" class="space-y-6">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-transparent outline-hidden transition-all resize-none"></textarea>
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <p class="text-xs text-slate-500 leading-relaxed italic">
                  Note: This form will open your default email application to complete the transmission.
                </p>

                <button type="submit" :disabled="formStatus === 'sending'"
                        class="w-full py-4 px-8 rounded-xl bg-(--brand) text-white font-bold text-lg shadow-lg hover:bg-(--brand-dark) disabled:opacity-50 disabled:cursor-not-allowed transition-all active:scale-95 flex items-center justify-center">
                  <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="animate-spin mr-2 size-5" />
                  {{ formStatus === 'sending' ? 'Preparing...' : 'Open Email Application' }}
                </button>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section class="py-20 lg:py-32 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">Frequently Asked Questions</h2>
          </div>
          <div class="space-y-4">
            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-100 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-slate-900">
                What areas in Fresno do you serve?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                As a local contractor based on E Dakota Ave, we serve the entire Fresno area, including surrounding neighborhoods in the Central Valley.
              </div>
            </details>
            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-100 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-slate-900">
                Are your facilities accessible?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                Yes, our premises feature both a wheelchair accessible entrance and a dedicated wheelchair accessible parking lot.
              </div>
            </details>
            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-100 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-slate-900">
                How can I get a quote for my project?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                You can reach us by phone at {{ b.phone }} or use our contact form above. We generally prefer an initial discussion to understand your project's scope before providing a detailed estimate.
              </div>
            </details>
            <details class="group p-6 rounded-2xl bg-slate-50 border border-slate-100 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex justify-between items-center cursor-pointer font-bold text-slate-900">
                Do you handle both commercial and residential projects?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="mt-4 text-slate-600 leading-relaxed">
                Yes, as a General Contractor, we have the expertise to manage structural improvements and renovations for both residential properties and commercial establishments.
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-50 border-t border-slate-200 pt-20 pb-28 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12">
          <!-- Brand -->
          <div class="col-span-1 md:col-span-2 lg:col-span-1">
            <span class="text-2xl font-bold tracking-tight text-slate-900">
              <span class="text-(--brand-ink)">CALIBER</span> CONTRACTING
            </span>
            <p class="mt-4 text-slate-500 leading-relaxed">
              Professional general contracting and project management services in Fresno, California. Building quality structures and lasting client relationships.
            </p>
          </div>

          <!-- Links -->
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Quick Links</h3>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-600 hover:text-(--brand-ink) transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <!-- Contact -->
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Contact</h3>
            <ul class="space-y-4">
              <li v-if="b?.phone" class="flex items-center text-slate-600">
                <UIcon name="i-lucide-phone" class="mr-3 size-4 shrink-0" />
                {{ b.phone }}
              </li>
              <li v-if="b?.address" class="flex items-start text-slate-600">
                <UIcon name="i-lucide-map-pin" class="mr-3 size-4 shrink-0 mt-1" />
                {{ b.address }}
              </li>
            </ul>
          </div>

          <!-- Availability -->
          <div>
            <h3 class="text-sm font-bold text-slate-900 uppercase tracking-widest mb-6">Availability</h3>
            <div class="p-4 bg-white rounded-xl border border-slate-100">
              <div class="flex items-center text-sm font-medium text-emerald-600">
                <span class="size-2 rounded-full bg-emerald-500 mr-2"></span>
                Accepting New Projects
              </div>
              <p class="mt-2 text-xs text-slate-500">Contact us to schedule a project consultation.</p>
            </div>
          </div>
        </div>

        <div class="mt-16 pt-8 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-slate-500">
            © {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <div class="flex space-x-6 text-sm text-slate-400">
            <span class="flex items-center">
              <UIcon name="i-lucide-accessibility" class="mr-1 size-4" /> 
              Accessible Premises
            </span>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY BAR -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-40 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 pb-[calc(12px+env(safe-area-inset-bottom))] shadow-[0_-4px_12px_rgba(0,0,0,0.05)]">
      <div class="flex gap-4">
        <a v-if="b?.phone" :href="`tel:${formatPhone(b.phone)}`" 
           class="flex-1 flex items-center justify-center px-4 py-4 rounded-xl bg-(--brand) text-white font-bold shadow-sm">
          <UIcon name="i-lucide-phone" class="mr-2 size-5" />
          Call
        </a>
        <a v-if="b?.address" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" 
           target="_blank" rel="noopener noreferrer"
           class="flex-1 flex items-center justify-center px-4 py-4 rounded-xl bg-slate-900 text-white font-bold shadow-sm">
          <UIcon name="i-lucide-navigation" class="mr-2 size-5" />
          Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth Scroll Margin for Sticky Header */
html {
  scroll-padding-top: 5rem;
}

/* Base Brand Text Color */
.text-brand { color: var(--brand); }
.bg-brand { background-color: var(--brand); }

/* Typography */
h1, h2, h3 {
  text-wrap: balance;
}

/* Transitions */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 200ms;
}

@media (prefers-reduced-motion: reduce) {
  .transition-all, .transition-transform, .transition-colors, .group-hover\:translate-x-1 {
    transition: none !important;
    transform: none !important;
  }
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
</template>
