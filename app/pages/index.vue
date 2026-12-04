<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "IH Beauty parlour salon & Academy",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Shop no 23, IH Beauty parlour salon & Academy, Basement of Aim Arcade, near Meezan Bank, D-12 Markaz D 12 Markaz D-12, Islamabad, 44000, Pakistan",
  complete_address: {
    borough: "D-12 Markaz",
    street: "Shop no 23, Basement of Aim Arcade, near Meezan Bank",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  phone: "+92 300 5610691",
  latitude: 33.7015208,
  longtitude: 72.94971389999999,
  place_id: "ChIJreUhCAC93zgRPnJJdiKzdx8",
  link: "https://www.google.com/maps/place/IH+Beauty+parlour+salon+%26+Academy/data=!4m7!3m6!1s0x38dfbd000821e5ad:0x1f77b3227649723e!8m2!3d33.7015208!4d72.9497139!16s%2Fg%2F11ylzpgrmq!19sChIJreUhCAC93zgRPnJJdiKzdx8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  review_count: 169,
  review_rating: 4.9,
  reviews_per_rating: {
    "1": 2,
    "2": 0,
    "3": 1,
    "4": 9,
    "5": 157
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfHYrn9IpOcss31AtdWbGeNl2BXB90EcbIWc8f6zIn99zBJ9q503irsg-42R6l8y0IDJSyqDx3e1VofOaIFh6A-qjBI-etkHN21Dz6fU8B9L5Xdfv6MpVCZwi4hKfV8Me70wa9X_WUOqX4=w408-h306-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Friday": ["11:30 AM–8:30 PM"],
    "Monday": ["11:30 AM–8:30 PM"],
    "Saturday": ["11:30 AM–8:30 PM"],
    "Sunday": ["11:30 AM–8:30 PM"],
    "Thursday": ["11:30 AM–8:30 PM"],
    "Tuesday": ["11:30 AM–8:30 PM"],
    "Wednesday": ["11:30 AM–8:30 PM"]
  },
  user_reviews: [
    {
      Name: "Syed Sehrish Batool",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIGIZPAjVhsWkE7EcTiwptmIJDEpp-v9QmtJEvbXbVbzUfMzQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Very good service its my 2rd time to came in this salon really satisfy and happy .keep it up done my Hydra facial  and eyes",
      published_at: "2026-11-16T12:54:27.083516Z"
    },
    {
      Name: "Dania Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJCHccLFIr1pZNkNv7IxMop5IpPw9uZIVwKIy80wbjI2YFMuA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had an amazing experience at IH beauty parlour and salon! Every single aspect—from the welcoming atmosphere and cleanliness to the quality of care—was top-notch.\nOwner Isma truly rocks! She is talented, attentive, and makes you feel completely comfortable and valued from the moment you walk in. Her skill and passion shine through in the results, and she goes above and beyond to make sure everything is spot-on.\nWhether you are visiting for makeup, hair, skin care, or salon treatments, I highly recommend booking with Isma. You will leave feeling confident and refreshed! You can also check out their work on Ih beauty parlour Saloon and academy (I.H).",
      published_at: "2026-11-18T19:09:11.790655Z"
    },
    {
      Name: "Kainat Unar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVD8_Nml5tdO5HRXQlMaR1aMdSc05oitFMS2cjh9Y-s8C8iCHvGFQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "The owner herself did my facial waxing and threading and her hand were so light on me i didn’t felt any pain .. reasonable price and humble staff ..",
      published_at: "2026-11-20T18:54:48.852841Z"
    },
    {
      Name: "Farah Mussarat",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVkAHTYBHd_F7UzLLGqGQfhgFd2A7_1iPAgURKY3URzYyJhvvLgtw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "V good service its my 3rd time to came in this salon really satisfy n happy .keep it up done my party makover n eyes brows.",
      published_at: "2026-10-08T15:21:23.043097Z"
    },
    {
      Name: "Sufana Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUU3WWRn7v8z6ToshoBLO-W9IImHDURW1RbtfWnaSwbz9zEFF_L=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had a wonderful experience at this beauty parlour! They did an amazing job with my haircut, and I absolutely loved the result. The service was great, and I’ll definitely be coming back again!",
      published_at: "2026-09-26T15:07:13.650167Z"
    }
  ]
}

const brandStyle = {
  '--brand': '#be185d',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#831843'
}

useSeoMeta({
  title: 'IH Beauty parlour salon & Academy | Beauty Salon in Islamabad',
  description: 'Premier beauty salon and academy in D-12 Markaz, Islamabad. Top-rated Hydra facials, party makeovers, hair styling, waxing, and beauty training.',
  ogTitle: 'IH Beauty parlour salon & Academy | Beauty Salon in Islamabad',
  ogDescription: 'Premier beauty salon and academy in D-12 Markaz, Islamabad. Top-rated Hydra facials, party makeovers, hair styling, waxing, and beauty training.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'IH Beauty parlour salon & Academy | Beauty Salon in Islamabad',
  twitterDescription: 'Premier beauty salon and academy in D-12 Markaz, Islamabad. Top-rated Hydra facials, party makeovers, hair styling, waxing, and beauty training.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longtitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const phoneDigits = computed(() => {
  return business.phone.replace(/[^\d+]/g, '')
})

const mapDirectionsUrl = computed(() => {
  if (business.latitude && business.longtitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longtitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longtitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longtitude}&z=16&output=embed`
  }
  return ''
})

const heroImageUrl = computed(() => {
  if (!business.thumbnail) return ''
  return business.thumbnail.replace(/=w\d+-h\d+-k-no/, '=w1200-k-no')
})

const servicesList = [
  {
    title: 'Hydra Facial & Skin Care',
    description: 'Refreshing facial treatments designed to cleanse, hydrate, and rejuvenate skin, as highlighted by our happy clients.'
  },
  {
    title: 'Party Makeover & Makeup',
    description: 'Glamorous makeover packages, eye makeup, and party looks customized for special events and occasions.'
  },
  {
    title: 'Haircuts & Styling',
    description: 'Expert hair care, precision haircuts, and styling tailored to complement your personal features and preferences.'
  },
  {
    title: 'Threading & Facial Waxing',
    description: 'Gentle facial waxing and eyebrow threading delivered with light-handed care and precision.'
  },
  {
    title: 'Beauty Academy Training',
    description: 'Professional beauty training courses and skill workshops hosted right here at our D-12 Markaz academy.'
  }
]

const whyChoosePoints = [
  {
    title: 'Gentle & Attentive Care',
    description: 'Clients praise the light hand and careful attention during facial waxing, threading, and skincare treatments.',
    reviewer: 'Kainat Unar'
  },
  {
    title: 'Consistently Satisfying Results',
    description: 'Repeat visitors trust our salon for return appointments in party makeovers, Hydra facials, and hair cuts.',
    reviewer: 'Farah Mussarat'
  },
  {
    title: 'Welcoming & Clean Atmosphere',
    description: 'We prioritize cleanliness, comfort, and professional hospitality so every client leaves refreshed.',
    reviewer: 'Dania Khan'
  }
]

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const todayDay = ref<string | null>(null)
const mobileMenuOpen = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

onMounted(() => {
  try {
    const dayName = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone || 'Asia/Karachi'
    }).format(new Date())
    todayDay.value = dayName
  } catch {
    todayDay.value = null
  }
})

function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeyDown(event: KeyboardEvent) {
  if (event.key === 'Escape' && mobileMenuOpen.value) {
    mobileMenuOpen.value = false
  }
}

function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function formatDate(isoString: string) {
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

function getInitials(name: string) {
  return name.split(' ').map(n => n[0]).join('').slice(0, 2).toUpperCase()
}

function handleImageError(event: Event) {
  const target = event.target as HTMLElement
  if (target) {
    target.style.display = 'none'
  }
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased" @keydown="handleKeyDown">
    <!-- Skip to content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:shadow-md focus:rounded-sm"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200 shadow-xs">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex flex-col focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">
          <span class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-stone-900">
            IH Beauty Parlour
          </span>
          <span class="text-xs font-medium tracking-wide text-(--brand-ink) uppercase">
            Salon &amp; Academy
          </span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8" aria-label="Main Navigation">
          <a href="#about" class="text-sm font-medium text-stone-700 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">About</a>
          <a href="#services" class="text-sm font-medium text-stone-700 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Services</a>
          <a href="#why-us" class="text-sm font-medium text-stone-700 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Why Choose Us</a>
          <a href="#reviews" class="text-sm font-medium text-stone-700 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Reviews</a>
          <a href="#hours" class="text-sm font-medium text-stone-700 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Hours</a>
          <a href="#location" class="text-sm font-medium text-stone-700 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs">Location</a>
        </nav>

        <!-- CTA Header Button -->
        <div class="hidden sm:flex items-center">
          <a
            :href="`tel:${phoneDigits}`"
            class="inline-flex items-center justify-center px-5 py-2.5 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) active:translate-y-px"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call {{ business.phone }}
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <div class="md:hidden flex items-center">
          <button
            type="button"
            class="p-2.5 text-stone-700 hover:text-stone-900 hover:bg-stone-100 rounded-sm focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div
        id="mobile-menu"
        v-show="mobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-md"
      >
        <a
          href="#about"
          class="block py-2.5 text-base font-medium text-stone-800 hover:text-(--brand-ink) border-b border-stone-100"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block py-2.5 text-base font-medium text-stone-800 hover:text-(--brand-ink) border-b border-stone-100"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#why-us"
          class="block py-2.5 text-base font-medium text-stone-800 hover:text-(--brand-ink) border-b border-stone-100"
          @click="closeMobileMenu"
        >Why Choose Us</a>
        <a
          href="#reviews"
          class="block py-2.5 text-base font-medium text-stone-800 hover:text-(--brand-ink) border-b border-stone-100"
          @click="closeMobileMenu"
        >Reviews</a>
        <a
          href="#hours"
          class="block py-2.5 text-base font-medium text-stone-800 hover:text-(--brand-ink) border-b border-stone-100"
          @click="closeMobileMenu"
        >Hours</a>
        <a
          href="#location"
          class="block py-2.5 text-base font-medium text-stone-800 hover:text-(--brand-ink) border-b border-stone-100"
          @click="closeMobileMenu"
        >Location</a>
        <div class="pt-2">
          <a
            :href="`tel:${phoneDigits}`"
            class="w-full inline-flex items-center justify-center px-5 py-3 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
            Call {{ business.phone }}
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white border-b border-stone-200 overflow-hidden py-12 lg:py-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center space-x-2 px-3 py-1 bg.brand-soft text-(--brand-ink) rounded-full text-xs font-semibold tracking-wide uppercase border border-rose-200">
                <UIcon name="i-lucide-sparkles" class="w-3.5 h-3.5" aria-hidden="true" />
                <span>D-12 Markaz · Islamabad</span>
              </div>

              <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-bold text-stone-900 tracking-tight text-balance leading-tight">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 font-normal leading-relaxed text-pretty">
                Professional beauty treatments, Hydra facials, party makeovers, precision threading, and hands-on academy training in D-12 Markaz.
              </p>

              <!-- Ratings Badge -->
              <div class="flex items-center space-x-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="w-5 h-5 fill-current" aria-hidden="true" />
                  <span class="ml-1.5 font-bold text-stone-900 text-lg">{{ business.review_rating }}</span>
                </div>
                <span class="text-stone-300">|</span>
                <a href="#reviews" class="text-sm font-medium text-stone-600 hover:text-(--brand-ink) underline underline-offset-4 decoration-stone-300">
                  Based on {{ business.review_count }} Google reviews
                </a>
              </div>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="`tel:${phoneDigits}`"
                  class="inline-flex items-center justify-center px-7 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-sm transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) active:translate-y-px"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2.5" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>

                <a
                  :href="mapDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-7 py-3.5 text-base font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300 rounded-sm transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-stone-400"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2.5 text-stone-600" aria-hidden="true" />
                  Get Directions
                </a>
              </div>
            </div>

            <!-- Hero Image Box -->
            <div v-if="heroImageUrl" class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-sm overflow-hidden shadow-xl border border-stone-200 bg-stone-100 aspect-4/3 sm:aspect-4/3">
                <img
                  :src="heroImageUrl"
                  :alt="`${business.title} – Beauty salon location in Islamabad`"
                  width="1200"
                  height="900"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-100 border-b border-stone-200 py-6">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 bg-rose-100 text-(--brand-ink) rounded-sm shrink-0">
                <UIcon name="i-lucide-star" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Rating</p>
                <p class="text-base font-bold text-stone-900">{{ business.review_rating }} / 5.0 ({{ business.review_count }})</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 bg-rose-100 text-(--brand-ink) rounded-sm shrink-0">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Location</p>
                <p class="text-base font-bold text-stone-900">D-12 Markaz, Islamabad</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 bg-rose-100 text-(--brand-ink) rounded-sm shrink-0">
                <UIcon name="i-lucide-clock" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Operating Hours</p>
                <p class="text-base font-bold text-stone-900">11:30 AM – 8:30 PM Daily</p>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start space-x-3">
              <div class="p-2.5 bg-rose-100 text-(--brand-ink) rounded-sm shrink-0">
                <UIcon name="i-lucide-sparkles" class="w-5 h-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-semibold text-stone-500 uppercase tracking-wider">Services</p>
                <p class="text-base font-bold text-stone-900">Salon &amp; Academy</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-20 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-2">About Our Salon</h2>
            <p class="font-serif text-2xl sm:text-3xl font-bold text-stone-900 tracking-tight leading-snug">
              Dedicated Beauty Services &amp; Professional Skill Training in Islamabad
            </p>
          </div>

          <div class="mt-8 grid grid-cols-1 lg:grid-cols-2 gap-10 items-start">
            <div class="space-y-4 text-stone-700 leading-relaxed text-base">
              <p>
                Located in the basement of Aim Arcade near Meezan Bank in D-12 Markaz, <strong class="font-semibold text-stone-900">IH Beauty parlour salon &amp; Academy</strong> delivers a full suite of personalized beauty, hair, skincare, and bridal makeover services.
              </p>
              <p>
                Whether you visit us for a relaxing Hydra facial, precise eyebrow threading, facial waxing, or a custom party haircut and makeover, our clients consistently highlight our gentle approach, comfortable atmosphere, and attentive attention to detail.
              </p>
              <p>
                In addition to client salon treatments, we host hands-on academy sessions to share professional technique and passion in skincare, makeup, and hair treatments.
              </p>
            </div>

            <div class="bg-stone-50 border border-stone-200 p-6 sm:p-8 rounded-sm space-y-4">
              <h3 class="font-serif text-lg font-bold text-stone-900">Key Highlights</h3>
              <ul class="space-y-3">
                <li class="flex items-start">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm text-stone-700">Client-favorite Hydra Facials and skin treatments</span>
                </li>
                <li class="flex items-start">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm text-stone-700">Gentle facial waxing and threading care</span>
                </li>
                <li class="flex items-start">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm text-stone-700">Party makeovers, makeup, and custom eye styling</span>
                </li>
                <li class="flex items-start">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm text-stone-700">Haircuts, hair treatments, and styling</span>
                </li>
                <li class="flex items-start">
                  <UIcon name="i-lucide-sparkles" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <span class="text-sm text-stone-700">Academy training for aspiring beauty professionals</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 sm:py-20 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-2">What We Offer</h2>
            <p class="font-serif text-2xl sm:text-3xl font-bold text-stone-900 tracking-tight">
              Salon Services &amp; Academy Offerings
            </p>
            <p class="mt-3 text-stone-600 text-sm">
              Discover our range of beauty treatments and client services in D-12 Markaz.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(service, index) in servicesList"
              :key="index"
              class="bg-white border border-stone-200 p-6 rounded-sm shadow-xs hover:border-rose-200 transition-colors"
            >
              <div class="w-10 h-10 bg-rose-50 border border-rose-100 flex items-center justify-center rounded-sm text-(--brand-ink) mb-4">
                <UIcon name="i-lucide-sparkles" class="w-5 h-5" aria-hidden="true" />
              </div>
              <h3 class="font-serif text-lg font-bold text-stone-900 mb-2">{{ service.title }}</h3>
              <p class="text-sm text-stone-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>

          <div class="mt-10 text-center">
            <a
              :href="`tel:${phoneDigits}`"
              class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
              Inquire About Appointments &amp; Classes
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 sm:py-20 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-2">Client Testimonials</h2>
            <p class="font-serif text-2xl sm:text-3xl font-bold text-stone-900 tracking-tight">
              Why Clients Choose IH Beauty Parlour
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="(point, idx) in whyChoosePoints"
              :key="idx"
              class="bg-stone-50 border border-stone-200 p-6 rounded-sm flex flex-col justify-between"
            >
              <div>
                <div class="text-amber-500 mb-3 flex items-center space-x-1">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="w-4 h-4 fill-current" aria-hidden="true" />
                </div>
                <h3 class="font-serif text-lg font-bold text-stone-900 mb-2">{{ point.title }}</h3>
                <p class="text-sm text-stone-600 leading-relaxed italic mb-4">
                  "{{ point.description }}"
                </p>
              </div>
              <div class="pt-3 border-t border-stone-200">
                <span class="text-xs font-medium text-stone-500">— Reviewer {{ point.reviewer }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 sm:py-20 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center mb-12">
            <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-2">Customer Feedback</h2>
            <p class="font-serif text-2xl sm:text-3xl font-bold text-stone-900 tracking-tight">
              Selected Client Reviews
            </p>
            <p class="mt-2 text-stone-600 text-sm">
              Rated {{ business.review_rating }} out of 5 based on {{ business.review_count }} Google reviews.
            </p>
          </div>

          <!-- Reviews Rating Overview -->
          <div class="max-w-2xl mx-auto bg-white border border-stone-200 p-6 rounded-sm mb-12 shadow-xs">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
              <div class="md:col-span-5 text-center border-b md:border-b-0 md:border-r border-stone-200 pb-6 md:pb-0">
                <div class="text-4xl font-extrabold text-stone-900 font-serif">{{ business.review_rating }}</div>
                <div class="flex justify-center text-amber-500 my-2">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" aria-hidden="true" />
                </div>
                <p class="text-xs text-stone-500 font-medium">Over {{ business.review_count }} total ratings</p>
              </div>

              <div class="md:col-span-7 space-y-2">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center text-xs text-stone-600">
                  <span class="w-12 font-medium">{{ star }} stars</span>
                  <div class="flex-1 mx-3 bg-stone-100 h-2 rounded-full overflow-hidden border border-stone-200">
                    <div
                      class="bg-amber-400 h-full rounded-full"
                      :style="{ width: `${((business.reviews_per_rating[String(star)] || 0) / business.review_count) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right font-semibold text-stone-700">
                    {{ business.reviews_per_rating[String(star)] || 0 }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- Review Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div
              v-for="(review, index) in business.user_reviews"
              :key="index"
              class="bg-white border border-stone-200 p-6 rounded-sm shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center space-x-3">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="`Profile photo of ${review.Name}`"
                      width="40"
                      height="40"
                      decoding="async"
                      loading="lazy"
                      class="w-10 h-10 rounded-full object-cover border border-stone-200"
                      @error="handleImageError"
                    />
                    <div v-else class="w-10 h-10 rounded-full bg-rose-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm border border-rose-200">
                      {{ getInitials(review.Name) }}
                    </div>
                    <div>
                      <p class="text-sm font-bold text-stone-900">{{ review.Name }}</p>
                      <p v-if="review.published_at" class="text-xs text-stone-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="w-4 h-4 fill-current" aria-hidden="true" />
                  </div>
                </div>

                <div class="text-sm text-stone-700 leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-4': !expandedReviews[index] && review.Description.length > 200 }">
                    {{ review.Description }}
                  </p>
                  <button
                    v-if="review.Description.length > 200"
                    type="button"
                    class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                    @click="toggleReview(index)"
                  >
                    {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                  </button>
                </div>
              </div>
            </div>
          </div>

          <div class="mt-10 text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-stone-800 bg-white hover:bg-stone-100 border border-stone-300 rounded-sm shadow-xs transition-colors"
            >
              <UIcon name="i-lucide-globe" class="w-4 h-4 mr-2 text-stone-500" aria-hidden="true" />
              Read all {{ business.review_count }} reviews on Google
            </a>
          </div>
        </div>
      </section>

      <!-- Hours Section -->
      <section id="hours" class="py-16 sm:py-20 bg-white border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-xl mx-auto">
            <div class="text-center mb-8">
              <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-2">Schedule</h2>
              <p class="font-serif text-2xl sm:text-3xl font-bold text-stone-900 tracking-tight">
                Opening Hours
              </p>
              <p class="mt-2 text-stone-600 text-sm">
                Open 7 days a week for client appointments.
              </p>
            </div>

            <div class="bg-stone-50 border border-stone-200 rounded-sm overflow-hidden shadow-xs divide-y divide-stone-200">
              <div
                v-for="day in daysOfWeek"
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="todayDay === day ? 'bg-rose-50/80 font-bold text-(--brand-ink)' : 'text-stone-700'"
              >
                <span class="flex items-center">
                  <span class="font-semibold">{{ day }}</span>
                  <span v-if="todayDay === day" class="ml-2.5 px-2 py-0.5 text-xs bg-(--brand) text-white rounded-full font-sans uppercase tracking-wider">
                    Today
                  </span>
                </span>
                <span>
                  {{ business.open_hours[day] ? business.open_hours[day].join(', ') : '11:30 AM–8:30 PM' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Location Section -->
      <section id="location" class="py-16 sm:py-20 bg-stone-50 border-b border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-10">
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="text-xs font-bold uppercase tracking-widest text-(--brand-ink) mb-2">Find Us</h2>
                <p class="font-serif text-2xl sm:text-3xl font-bold text-stone-900 tracking-tight">
                  Visit Our Salon &amp; Academy
                </p>
              </div>

              <div class="space-y-4 text-stone-700 text-sm">
                <div class="flex items-start">
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="font-semibold text-stone-900 block mb-1">Full Address</strong>
                    <p class="leading-relaxed">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start">
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="font-semibold text-stone-900 block mb-1">Phone Contact</strong>
                    <a :href="`tel:${phoneDigits}`" class="text-(--brand-ink) hover:underline font-semibold">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start">
                  <UIcon name="i-lucide-clock" class="w-5 h-5 text-(--brand-ink) mr-3 shrink-0 mt-0.5" aria-hidden="true" />
                  <div>
                    <strong class="font-semibold text-stone-900 block mb-1">Daily Timings</strong>
                    <p>Monday – Sunday: 11:30 AM – 8:30 PM</p>
                  </div>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="mapDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 mr-2" aria-hidden="true" />
                  Get Google Maps Directions
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="w-full h-80 sm:h-96 rounded-sm overflow-hidden border border-stone-200 shadow-sm bg-stone-200">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center p-6 text-center text-stone-500">
                  <p>Map coordinates unavailable. Use Google Maps link for directions.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA Section -->
      <section class="py-16 bg-white border-b border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-stone-900">
            Ready to Book Your Salon Visit or Academy Class?
          </h2>
          <p class="text-stone-600 text-base max-w-xl mx-auto">
            Give us a call to confirm availability for Hydra facials, hair treatments, makeovers, or academy training details.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              :href="`tel:${phoneDigits}`"
              class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-sm shadow-sm transition-colors"
            >
              <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2.5" aria-hidden="true" />
              Call {{ business.phone }}
            </a>
            <a
              :href="mapDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 text-base font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300 rounded-sm transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2.5 text-stone-600" aria-hidden="true" />
              Directions on Maps
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-300 py-12">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-stone-800">
          <div class="md:col-span-5 space-y-3">
            <span class="font-serif text-xl font-bold text-white block">
              {{ business.title }}
            </span>
            <p class="text-sm text-stone-400 leading-relaxed max-w-sm">
              Beauty salon and academy in D-12 Markaz, Islamabad offering Hydra facials, hair care, makeovers, and professional beauty training.
            </p>
          </div>

          <div class="md:col-span-3 space-y-2 text-sm">
            <span class="font-bold text-white block uppercase tracking-wider text-xs mb-3">Quick Links</span>
            <a href="#about" class="block text-stone-400 hover:text-white transition-colors">About</a>
            <a href="#services" class="block text-stone-400 hover:text-white transition-colors">Services</a>
            <a href="#reviews" class="block text-stone-400 hover:text-white transition-colors">Reviews</a>
            <a href="#hours" class="block text-stone-400 hover:text-white transition-colors">Hours</a>
            <a href="#location" class="block text-stone-400 hover:text-white transition-colors">Location</a>
          </div>

          <div class="md:col-span-4 space-y-2 text-sm">
            <span class="font-bold text-white block uppercase tracking-wider text-xs mb-3">Contact &amp; Location</span>
            <p class="text-stone-400">{{ business.complete_address.street }}</p>
            <p class="text-stone-400">{{ business.complete_address.borough }}, {{ business.complete_address.city }}</p>
            <p class="pt-2">
              <a :href="`tel:${phoneDigits}`" class="text-white hover:underline font-semibold">
                {{ business.phone }}
              </a>
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>© {{ currentYear }} {{ business.title }}. All rights reserved.</p>
          <a
            :href="business.link"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-2 sm:mt-0 text-stone-400 hover:text-white transition-colors"
          >
            View Google Maps Listing
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
