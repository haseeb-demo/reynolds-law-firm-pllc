<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Embedded fallback business data
const EMBEDDED_DATA = {
  longitude: -111.930684,
  input_id: "834d4bea-6716-418b-8d8d-3dce0faeda36",
  link: "https://www.google.com/maps/place/Reynolds+Law+Firm,+PLLC/data=!4m7!3m6!1s0x872b0618dd5c2d19:0x44abc7bb4d5436df!8m2!3d33.3784733!4d-111.930684!16s%2Fg%2F11c56rfb04!19sChIJGS1c3RgGK4cR3zZUTbvHq0Q?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "4948268222866798303",
  title: "Reynolds Law Firm, PLLC",
  categories: ["Attorney"],
  category: "Attorney",
  address: "700 E Baseline Rd Ste D-3, Tempe, AZ 85283",
  open_hours: {
    Friday: ["9 AM–4 PM"],
    Monday: ["9 AM–4 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"],
    Thursday: ["9 AM–4 PM"],
    Tuesday: ["9 AM–4 PM"],
    Wednesday: ["9 AM–4 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "(602) 253-6141",
  plus_code: "93H9+9P Tempe, Arizona",
  review_count: 16,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 15
  },
  latitude: 33.378473299999996,
  longtitude: -111.930684,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://streetviewpixels-pa.googleapis.com/v1/thumbnail?panoid=koMW90pqMlPlAnCIV7AQug&cb_client=search.gws-prod.grass&w=408&h=240&yaw=190.73523&pitch=0&thumbfov=100",
  timezone: "America/Phoenix",
  price_range: "",
  data_id: "0x872b0618dd5c2d19:0x44abc7bb4d5436df",
  street_view_url: "",
  place_id: "ChIJGS1c3RgGK4cR3zZUTbvHq0Q",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  complete_address: {
    borough: "South Tempe",
    street: "700 E Baseline Rd Ste D-3",
    city: "Tempe",
    postal_code: "85283",
    state: "Arizona",
    country: "US"
  },
  credit_cards_accepted: null,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Craig Puleio",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX9JOfxQ8oJVu_Mfg6M0pwXzdxBljJiWZf4kjTuPDE6TS_o5ZC3=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I highly recommend Reynolds Law Firm! I had an excellent experience working with Jessica and Nikki throughout my divorce, and I couldn’t have been happier with the outcome. They were professional, knowledgeable, supportive, and truly made a difficult time in my life much easier to navigate. I felt confident knowing I had a team that genuinely cared and had my best interests at heart.\n\nI was so impressed with their service that I trusted them again to help prepare my will. That speaks volumes about the level of confidence and trust I have in their firm.\n\nWhether you’re going through a difficult divorce or need help planning for the future, I highly recommend Reynolds Law Firm. They are professional, trustworthy, and truly outstanding at what they do. Thank you for making a difference when it mattered most!",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xSalgzcG1TbWcxUTNoSFkwMXZOM05HWVU5U1ZWRRAB",
      published_at: "2026-11-04T20:24:41.474671Z"
    },
    {
      Name: "Brandon Jessie",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV-4aTLsBFIadflrZd9vqCwNVVO_vBajU3gt0VDP9BSJW9fA_xH4g=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I can not recommend Jessica Reynolds enough. I have sent probably 3 different people her way to help them get through a divorce. This is due to the absolutely stellar job she did to help me navigate a divorce. She is fair, efficient, and genuinely understands the emotions that come up during a divorce and works hard to ensure that they do not cause you trouble later on. She wants the best for her clients and their families. Her staff is extremely supportive and knows the ins and outs of the AZ legal system.\n\nAgain, I can not say enough good things about Reynolds law. If you are looking for someone that specializes in family law, you are doing yourself a disservice by not hiring her.",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2pNd1R6Uk5TRUk1VVZWWU5URmxjVTk1TTJSRmRWRRAB",
      published_at: "2026-11-04T22:45:06.073175Z"
    },
    {
      Name: "Russell Dale",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLss7JIUcAqX0UawiHYT1hXPx9Ugf8D_ppGOU5QowqClBwTKw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I have been a client of Jessica’s on and off for more than three years, and I can honestly say she has been a heaven-sent attorney. She is definitely not your typical lawyer.\n\nJessica never made me feel like I was just another case. She took the time to understand my situation, explain the legal process, and make sure I felt heard throughout the process. Her knowledge of the law is clear, and she is determined, prepared, and willing to fight for the best possible outcome for her clients.\n\nI truly appreciate everything Jessica has done for me and would strongly recommend her to anyone looking for an attorney who genuinely cares and knows how to advocate effectively.",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2nNdE1qRkVjbGg1Tm1KWlNrMW9RbGxCWWpCb1JWRRAB",
      published_at: "2026-11-03T01:58:17.666892Z"
    },
    {
      Name: "Carlos Moleda",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIXrGNxvDVh79AqasKu13xIJg_UdcYUPyn1YiUqGM0anQHboQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Raynolds Law Firm assisted me with my divorce procedures and I was exceptionaly satisfied. Jessica Reynolds performed an incredible job to ensure I had a good and positive final result to my divorce, which we did. Thank you Jessica and Nikki.",
      Images: null,
      When: "2 weeks ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xCWE1FdDVSM1ZoT1hJemJVbFhZVFJCV2psbFRuYxAB",
      published_at: "2026-11-18T15:42:39.997187Z"
    },
    {
      Name: "Robert Proctor",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJNgk0bxK2BxYqa6ddPBWp95nAFwaPdcPIY1CaQGy1LanfSAA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "When you really need a lawyer, it is hard to know where to go. I had an unexpected petition from my wife for divorce and I had to ask around for who was recommended. I didn't know how it would go, but I found the help I needed at Reynolds Law Firm. I was given honest advice on what I could expect, what the law requires and what I needed to do in response, and what not to do. I retained this firm and never regretted it. The divorce was long and painful, but it could have been much worse if I didn't get the professional guidance to help me deal with my ex and the court at every step. I also found other support systems, so I would recommend those, too, to take care of the emotional damage of divorce. I learned I can survive and thrive. A good support system is worth the investment.",
      Images: null,
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xKcWVFRkhZV1UyU0dwQ05VNVFZa0ZYUW1kSFRIYxAB",
      published_at: "2026-11-04T21:56:46.139863Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live data with fallback to embedded dataset
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive helper functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Consolidated Business Data Proxy
const b = computed(() => {
  const source = live.value && typeof live.value === 'object' ? live.value : EMBEDDED_DATA
  return source as Record<string, any>
})

// Business Basics
const title = computed(() => cleanString(b.value?.title) || 'Reynolds Law Firm, PLLC')
const category = computed(() => cleanString(b.value?.category) || 'Attorney')
const phone = computed(() => cleanString(b.value?.phone))
const phoneTel = computed(() => phone.value.replace(/[^0-9+]/g, ''))
const formattedAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr
  const ca = b.value?.complete_address
  if (ca) {
    const parts = [ca.street, ca.city, ca.state, ca.postal_code].map(cleanString).filter(Boolean)
    if (parts.length) return parts.join(', ')
  }
  return 'Tempe, AZ 85283'
})
const cityState = computed(() => {
  const ca = b.value?.complete_address
  const city = cleanString(ca?.city) || 'Tempe'
  const state = cleanString(ca?.state) || 'AZ'
  return `${city}, ${state}`
})

const rating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 16)
const googleMapsLink = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(title.value + ' ' + formattedAddress.value)}`)

const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
  }
  if (formattedAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(formattedAddress.value)}&z=15&output=embed`
  }
  return ''
})

// Business Attributes (Accessibility, etc.)
const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = safeArray(b.value?.about)
  for (const group of aboutGroups) {
    const opts = safeArray((group as any)?.options)
    for (const opt of opts) {
      if ((opt as any)?.enabled && (opt as any)?.name) {
        result.push(cleanString((opt as any).name))
      }
    }
  }
  return result
})

// Review Processing & Deduplication
interface ProcessedReview {
  id: string
  name: string
  rating: number
  text: string
  date: string
  profilePic: string
}

const reviewsList = computed<ProcessedReview[]>(() => {
  const raw = [...safeArray(b.value?.user_reviews), ...safeArray(b.value?.user_reviews_extended)]
  const seen = new Set<string>()
  const result: ProcessedReview[] = []

  for (const r of raw) {
    if (!r || typeof r !== 'object') continue
    const id = cleanString(r.review_id) || cleanString(r.Name) + cleanString(r.published_at)
    if (!id || seen.has(id)) continue

    const text = cleanString(r.text_original) || cleanString(r.text_translated) || cleanString(r.Description)
    if (!text) continue

    seen.add(id)
    const name = cleanString(r.Name) || 'Anonymous Client'
    const ratingVal = safeNumber(r.Rating) ?? safeNumber(r.rating_float) ?? 5
    const profilePic = cleanString(r.ProfilePicture)

    // Format date cleanly
    let dateStr = cleanString(r.When)
    if (r.published_at) {
      try {
        const d = new Date(r.published_at)
        if (!isNaN(d.getTime())) {
          dateStr = d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })
        }
      } catch {
        // keep fallback dateStr
      }
    }

    result.push({
      id,
      name,
      rating: ratingVal,
      text,
      date: dateStr || 'Verified Review',
      profilePic
    })
    if (result.length >= 6) break
  }

  return result
})

// Rating Distribution Visualization
const ratingDistribution = computed(() => {
  const counts = b.value?.reviews_per_rating || { "5": 15, "4": 0, "3": 0, "2": 0, "1": 1 }
  const total = reviewCount.value || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = safeNumber(counts[stars.toString()]) || 0
    const pct = Math.round((count / total) * 100)
    return { stars, count, pct }
  })
})

// Opening Hours Processing
const hoursList = computed(() => {
  const rawHours = b.value?.open_hours
  const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  if (!rawHours || typeof rawHours !== 'object') return []

  return daysOrder.map(day => {
    const dayVal = rawHours[day]
    let schedule = 'Closed'
    if (Array.isArray(dayVal) && dayVal.length > 0) {
      schedule = dayVal.map(s => cleanString(s)).filter(Boolean).join(', ') || 'Closed'
    } else if (typeof dayVal === 'string' && dayVal.trim()) {
      schedule = cleanString(dayVal)
    }
    return { day, schedule, isClosed: schedule.toLowerCase() === 'closed' }
  })
})

// Today's Day Tracking (Client side onMounted to prevent SSR hydration discrepancy)
const todayDayName = ref<string>('')

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'America/Phoenix'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayDayName.value = formatter.format(new Date())
  } catch {
    const fallbackDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = fallbackDays[new Date().getDay()]
  }
})

// Interactive Image Handler (hide broken images)
const hiddenImages = ref<Record<string, boolean>>({})
function onImageError(key: string) {
  hiddenImages.value[key] = true
}

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact Form State & Validation
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  const nameClean = formState.name.trim()
  if (!nameClean) {
    formErrors.name = 'Please enter your full name.'
    valid = false
  } else if (nameClean.length > 100) {
    formErrors.name = 'Name must be 100 characters or fewer.'
    valid = false
  }

  const emailClean = formState.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailClean) {
    formErrors.email = 'Please enter your email address.'
    valid = false
  } else if (!emailRegex.test(emailClean) || emailClean.length > 254) {
    formErrors.email = 'Please enter a valid email address.'
    valid = false
  }

  const messageClean = formState.message.trim()
  if (!messageClean) {
    formErrors.message = 'Please provide details about your legal matter.'
    valid = false
  } else if (messageClean.length > 2000) {
    formErrors.message = 'Message must be 2000 characters or fewer.'
    valid = false
  }

  return valid
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.website) {
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened with your enquiry pre-filled.'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  const targetEmail = cleanString(b.value?.emails?.[0]) || 'contact@reynoldslawaz.example'
  const nameVal = formState.name.trim()
  const emailVal = formState.email.trim()
  const phoneVal = formState.phone.trim()
  const messageVal = formState.message.trim()

  const subject = `Legal Enquiry from ${nameVal} via Website`
  let body = `Name: ${nameVal}\nEmail: ${emailVal}\n`
  if (phoneVal) body += `Phone: ${phoneVal}\n`
  body += `\nMessage / Legal Issue:\n${messageVal}`

  const mailtoUrl = `mailto:${encodeURIComponent(targetEmail)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email application should have opened. If it did not open automatically, please email us directly at ${phone.value ? 'or call ' + phone.value : 'our office'}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to launch your email client automatically. Please call our office directly at ${phone.value} to schedule a consultation.`
  }
}

// SEO & Structured Data Setup
const metaTitle = computed(() => `${title.value} | Family Law & Legal Services in ${cityState.value}`)
const metaDesc = computed(() => `Reynolds Law Firm, PLLC provides experienced, compassionate legal representation in Tempe, AZ. Specializing in family law, divorce guidance, and estate planning with a 4.8 star rating.`)

useSeoMeta({
  title: metaTitle.value,
  description: metaDesc.value,
  ogTitle: metaTitle.value,
  ogDescription: metaDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle.value,
  twitterDescription: metaDesc.value
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '700 E Baseline Rd Ste D-3',
      addressLocality: b.value?.complete_address?.city || 'Tempe',
      addressRegion: b.value?.complete_address?.state || 'AZ',
      postalCode: b.value?.complete_address?.postal_code || '85283',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: lat.value && lng.value ? {
      '@type': 'GeoCoordinates',
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: hoursList.value.filter(h => !h.isClosed).map(h => ({
      '@type': 'OpeningHoursSpecification',
      dayOfWeek: h.day,
      opens: '09:00',
      closes: '16:00'
    }))
  })
])

// Mandatory OG declarations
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

// Practice Areas & Data-supported Features
const practiceAreas = [
  {
    icon: 'i-lucide-users',
    title: 'Divorce & Family Law',
    description: 'Empathetic, structured representation through marital dissolution, custody matters, and family legal proceedings. Focused on fair, efficient outcomes that protect you and your loved ones.'
  },
  {
    icon: 'i-lucide-file-text',
    title: 'Wills & Estate Planning',
    description: 'Comprehensive future planning services to secure your estate, protect assets, and ensure your wishes are legally documented with precision and care.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Court Advocacy & Negotiation',
    description: 'Determined legal representation in court and settlement negotiations. Dedicated to making complex Arizona legal processes clear, accessible, and manageable.'
  }
]

const whyChooseUsPoints = [
  {
    icon: 'i-lucide-heart-handshake',
    title: 'Compassionate & Supportive Approach',
    description: 'Clients frequently note our legal team genuinely cares about their emotional well-being and guides them through difficult life transitions with true empathy.'
  },
  {
    icon: 'i-lucide-scale',
    title: 'Thorough Knowledge of Arizona Law',
    description: 'Deep familiarity with local courts, family law statutes, and legal procedures ensures your case is handled with efficiency and strategic focus.'
  },
  {
    icon: 'i-lucide-message-square',
    title: 'Clear, Honest Legal Guidance',
    description: 'We demystify the legal process by listening carefully, setting realistic expectations, and keeping you fully informed at every stage of your representation.'
  }
]

const faqItems = [
  {
    q: 'What areas of law does Reynolds Law Firm specialize in?',
    a: 'Reynolds Law Firm, PLLC primarily focuses on Family Law, including divorce proceedings, legal guidance through sensitive family matters, and Will & Estate Planning services.'
  },
  {
    q: 'Where is Reynolds Law Firm located?',
    a: 'Our office is located at 700 E Baseline Rd Ste D-3 in Tempe, Arizona (85283), conveniently serving clients across Tempe, South Tempe, and the surrounding East Valley areas.'
  },
  {
    q: 'What are your regular office hours?',
    a: 'We are open Monday through Friday from 9:00 AM to 4:00 PM. We are closed on Saturdays and Sundays.'
  },
  {
    q: 'Is the office wheelchair accessible?',
    a: 'Yes. Our facility features a wheelchair accessible entrance, accessible parking spaces, and an accessible restroom for client convenience.'
  },
  {
    q: 'How can I schedule a legal consultation?',
    a: 'You can contact our office by phone at (602) 253-6141 during office hours or complete the consultation contact form on this page to initiate an enquiry.'
  }
]
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-200 selection:text-slate-900"
    style="
      --brand: #1e3a8a;
      --brand-dark: #1e293b;
      --brand-soft: #f0f4f8;
      --brand-ink: #1e3a8a;
    "
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-slate-900 text-white rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          
          <!-- Brand Logo / Title -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden rounded-md p-1">
            <div class="size-10 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-(--brand-dark) transition-colors">
              R
            </div>
            <div class="flex flex-col">
              <span class="font-serif font-bold text-lg leading-tight tracking-tight text-slate-900 group-hover:text-(--brand-ink) transition-colors">
                {{ title }}
              </span>
              <span class="text-xs text-slate-500 font-medium tracking-wide uppercase">
                {{ category }} &bull; {{ cityState }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-slate-900 transition-colors">About</a>
            <a href="#services" class="hover:text-slate-900 transition-colors">Practice Areas</a>
            <a href="#reviews" class="hover:text-slate-900 transition-colors">Client Reviews</a>
            <a href="#hours" class="hover:text-slate-900 transition-colors">Hours</a>
            <a href="#location" class="hover:text-slate-900 transition-colors">Location</a>
            <a href="#faq" class="hover:text-slate-900 transition-colors">FAQ</a>
          </nav>

          <!-- Desktop Header CTA -->
          <div class="hidden md:flex items-center gap-4">
            <a 
              v-if="phone" 
              :href="`tel:${phoneTel}`"
              class="inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
              <span>{{ phone }}</span>
            </a>
            <a 
              href="#contact"
              class="inline-flex items-center justify-center px-5 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            >
              Contact Office
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <div class="flex md:hidden items-center gap-2">
            <a 
              v-if="phone" 
              :href="`tel:${phoneTel}`" 
              class="p-2 rounded-lg text-slate-700 bg-slate-100 hover:bg-slate-200"
              aria-label="Call Reynolds Law Firm"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
            </a>
            <button
              type="button"
              class="p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-400"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>

        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-slate-700">
          <a href="#about" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">About the Firm</a>
          <a href="#services" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Practice Areas</a>
          <a href="#reviews" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Client Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Opening Hours</a>
          <a href="#location" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Location & Directions</a>
          <a href="#faq" class="px-3 py-2 rounded-md hover:bg-slate-50" @click="closeMobileMenu">Frequently Asked Questions</a>
        </nav>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-2">
          <a 
            href="#contact" 
            class="w-full text-center px-4 py-3 rounded-lg text-white font-semibold bg-(--brand) hover:bg-(--brand-dark)"
            @click="closeMobileMenu"
          >
            Contact Office
          </a>
        </div>
      </div>
    </header>

    <!-- Main Content Body -->
    <main id="main-content">

      <!-- HERO SECTION -->
      <section class="relative pt-12 pb-16 md:pt-20 md:pb-28 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Copy -->
            <div class="lg:col-span-7 space-y-6">
              
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-scale" class="size-4" />
                <span>Family Law & Estate Legal Services</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold text-slate-900 tracking-tight leading-tight text-balance">
                {{ title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Dedicated legal representation in Tempe, Arizona. Providing compassionate guidance, thorough legal advocacy, and clear direction through family law matters, divorce, and estate planning.
              </p>

              <!-- Rating Badge & Key Facts -->
              <div class="flex flex-wrap items-center gap-6 pt-2">
                <div class="flex items-center gap-3 px-4 py-2 bg-amber-50/80 border border-amber-200/60 rounded-xl">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <div class="text-sm">
                    <span class="font-bold text-slate-900">{{ rating }}</span>
                    <span class="text-slate-600 ml-1">({{ reviewCount }} client reviews)</span>
                  </div>
                </div>

                <div class="flex items-center gap-2 text-sm text-slate-600">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-slate-400 shrink-0" />
                  <span>{{ formattedAddress }}</span>
                </div>
              </div>

              <!-- Hero Actions -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm text-base text-center"
                >
                  <UIcon name="i-lucide-mail" class="size-5 mr-2" />
                  Request Consultation
                </a>
                <a 
                  v-if="phone"
                  :href="`tel:${phoneTel}`" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors text-base text-center"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2 text-(--brand-ink)" />
                  Call {{ phone }}
                </a>
              </div>

            </div>

            <!-- Hero Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl bg-slate-900 p-8 text-white shadow-xl overflow-hidden border border-slate-800">
                <!-- Background Accent Graphic -->
                <div class="absolute -right-12 -bottom-12 size-64 bg-slate-800/50 rounded-full blur-2xl pointer-events-none"></div>

                <div class="relative z-10 space-y-6">
                  
                  <div class="flex items-center justify-between border-b border-slate-800 pb-4">
                    <div class="flex items-center gap-2">
                      <UIcon name="i-lucide-building-2" class="size-5 text-amber-400" />
                      <span class="font-semibold text-sm uppercase tracking-wider text-slate-300">Office Snapshot</span>
                    </div>
                    <span class="text-xs px-2.5 py-1 rounded-md bg-emerald-500/20 text-emerald-300 font-medium">
                      Tempe Practice
                    </span>
                  </div>

                  <!-- Thumbnail Image if available -->
                  <div 
                    v-if="b?.thumbnail && !hiddenImages['hero-thumb']" 
                    class="relative aspect-video rounded-lg overflow-hidden bg-slate-800"
                  >
                    <img 
                      :src="b.thumbnail" 
                      :alt="title" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="onImageError('hero-thumb')"
                    />
                  </div>

                  <div class="space-y-4">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                      <div>
                        <h4 class="font-medium text-sm text-slate-200">Individual & Family Advocacy</h4>
                        <p class="text-xs text-slate-400 mt-0.5">Attentive guidance tailored to your specific legal circumstances.</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                      <div>
                        <h4 class="font-medium text-sm text-slate-200">Arizona Legal Expertise</h4>
                        <p class="text-xs text-slate-400 mt-0.5">In-depth familiarity with local courts and family law statutes.</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3" v-if="enabledAttributes.length > 0">
                      <UIcon name="i-lucide-accessibility" class="size-5 text-emerald-400 shrink-0 mt-0.5" />
                      <div>
                        <h4 class="font-medium text-sm text-slate-200">Accessible Facility</h4>
                        <p class="text-xs text-slate-400 mt-0.5">Wheelchair accessible entrance, parking, and restroom.</p>
                      </div>
                    </div>
                  </div>

                  <div class="pt-2 border-t border-slate-800 flex items-center justify-between text-xs text-slate-400">
                    <span>Baseline Rd & Country Club area</span>
                    <a :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="text-amber-400 hover:underline flex items-center gap-1">
                      View on Map
                      <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>

                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / STATS STRIP -->
      <section class="border-y border-slate-200 bg-slate-100/70 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-xs">
              <div class="text-3xl font-bold font-serif text-slate-900">{{ rating }} / 5.0</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Average Review Rating</div>
            </div>

            <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-xs">
              <div class="text-3xl font-bold font-serif text-slate-900">15 / 16</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">5-Star Client Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-xs">
              <div class="text-3xl font-bold font-serif text-slate-900">Tempe, AZ</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Primary Location</div>
            </div>

            <div class="p-4 rounded-xl bg-white border border-slate-200/80 shadow-xs">
              <div class="text-3xl font-bold font-serif text-slate-900">Mon &ndash; Fri</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">9:00 AM &ndash; 4:00 PM</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 md:py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                About The Practice
              </div>

              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Empathetic Counsel, Determined Legal Representation
              </h2>

              <p class="text-slate-600 leading-relaxed">
                At {{ title }}, legal representation is centered around genuine care, transparent advice, and clear communication. Navigating divorce or legal proceedings can be emotionally challenging; our goal is to streamline the process while safeguarding your interests.
              </p>

              <p class="text-slate-600 leading-relaxed">
                Whether you require structured support through family law matters or assistance preparing legal wills to secure your future, our office provides knowledgeable guidance every step of the way.
              </p>

              <!-- Verified Attributes Checklist -->
              <div class="pt-4 border-t border-slate-100 space-y-3" v-if="enabledAttributes.length > 0">
                <h3 class="text-sm font-semibold text-slate-900 uppercase tracking-wider">Office Accessibility Features</h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                  <div 
                    v-for="(attr, idx) in enabledAttributes" 
                    :key="idx"
                    class="flex items-center gap-2 text-sm text-slate-700"
                  >
                    <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-600 shrink-0" />
                    <span>{{ attr }}</span>
                  </div>
                </div>
              </div>

            </div>

            <!-- Client Quotes Highlight Box -->
            <div class="lg:col-span-6">
              <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200/80 shadow-xs space-y-6">
                <div class="flex items-center gap-3 text-slate-900 font-serif font-bold text-lg">
                  <UIcon name="i-lucide-quote" class="size-6 text-(--brand-ink)" />
                  <span>Client Perspectives</span>
                </div>

                <blockquote class="text-slate-700 italic leading-relaxed text-sm">
                  &ldquo;They were professional, knowledgeable, supportive, and truly made a difficult time in my life much easier to navigate. I felt confident knowing I had a team that genuinely cared.&rdquo;
                </blockquote>

                <div class="text-xs text-slate-500 border-t border-slate-200/60 pt-4 flex justify-between items-center">
                  <span>Verified Feedback from Recent Client</span>
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-amber-400" />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS -->
      <section id="services" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-200 text-slate-800 text-xs font-semibold uppercase tracking-wider">
              Legal Services
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Primary Practice Areas
            </h2>
            <p class="text-slate-600 text-lg">
              Focused legal solutions designed to protect your rights, family, and future.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(area, index) in practiceAreas" 
              :key="index"
              class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="area.icon" class="size-6" />
                </div>
                <h3 class="font-serif font-bold text-xl text-slate-900">
                  {{ area.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ area.description }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-100">
                <a 
                  href="#contact" 
                  class="inline-flex items-center text-sm font-semibold text-(--brand-ink) hover:underline gap-1"
                >
                  Inquire About This Service
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 md:py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Why Clients Choose Reynolds Law Firm
            </h2>
            <p class="text-slate-600">
              Grounded in legal competence and client-first commitment.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(point, idx) in whyChooseUsPoints" 
              :key="idx"
              class="space-y-4 p-6 rounded-xl bg-slate-50/50 border border-slate-100"
            >
              <div class="size-10 rounded-lg bg-slate-900 text-white flex items-center justify-center">
                <UIcon :name="point.icon" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">
                {{ point.title }}
              </h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                {{ point.description }}
              </p>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="py-16 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-white">
            Need Clear Legal Advice for Your Situation?
          </h2>
          <p class="text-slate-300 max-w-2xl mx-auto text-base">
            Reach out to our Tempe office today to discuss your family law or estate planning needs with a dedicated professional.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              href="#contact" 
              class="w-full sm:w-auto px-6 py-3.5 rounded-xl font-semibold bg-white text-slate-900 hover:bg-slate-100 transition-colors shadow-sm"
            >
              Send an Online Enquiry
            </a>
            <a 
              v-if="phone"
              :href="`tel:${phoneTel}`"
              class="w-full sm:w-auto px-6 py-3.5 rounded-xl font-semibold border border-slate-700 bg-slate-800 hover:bg-slate-700 text-white transition-colors"
            >
              Call Office: {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- CLIENT REVIEWS SECTION -->
      <section id="reviews" class="py-16 md:py-24 bg-white border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-amber-100 text-amber-900 text-xs font-semibold uppercase tracking-wider">
                Client Testimonials
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Selected Client Reviews
              </h2>
              <p class="text-slate-600">
                Read real feedback from clients who have partnered with Reynolds Law Firm for legal representation in Arizona.
              </p>

              <!-- Rating Summary Box -->
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200/80 space-y-4">
                <div class="flex items-baseline gap-3">
                  <span class="text-4xl font-serif font-bold text-slate-900">{{ rating }}</span>
                  <div class="flex flex-col">
                    <div class="flex text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                    </div>
                    <span class="text-xs text-slate-500 mt-1">Based on {{ reviewCount }} verified reviews</span>
                  </div>
                </div>

                <!-- Rating Bars -->
                <div class="space-y-2 pt-2 border-t border-slate-200/60">
                  <div 
                    v-for="dist in ratingDistribution" 
                    :key="dist.stars"
                    class="flex items-center gap-3 text-xs text-slate-600"
                  >
                    <span class="w-12 text-right">{{ dist.stars }} stars</span>
                    <div class="grow h-2 rounded-full bg-slate-200 overflow-hidden">
                      <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${dist.pct}%` }"></div>
                    </div>
                    <span class="w-8">{{ dist.count }}</span>
                  </div>
                </div>
              </div>

            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-7 grid grid-cols-1 gap-6">
              <div 
                v-for="review in reviewsList" 
                :key="review.id"
                class="p-6 rounded-2xl bg-slate-50/80 border border-slate-200/80 space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div 
                      v-if="review.profilePic && !hiddenImages[review.id]" 
                      class="size-10 rounded-full overflow-hidden bg-slate-200"
                    >
                      <img 
                        :src="review.profilePic" 
                        :alt="review.name"
                        class="w-full h-full object-cover"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        @error="onImageError(review.id)"
                      />
                    </div>
                    <div v-else class="size-10 rounded-full bg-slate-800 text-white font-bold flex items-center justify-center text-sm">
                      {{ review.name.charAt(0) }}
                    </div>
                    <div>
                      <h4 class="font-semibold text-slate-900 text-sm">{{ review.name }}</h4>
                      <span class="text-xs text-slate-500">{{ review.date }}</span>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon v-for="i in review.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>

                <p class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                  &ldquo;{{ review.text }}&rdquo;
                </p>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-12 gap-12 items-center">
            
            <div class="md:col-span-5 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-200 text-slate-800 text-xs font-semibold uppercase tracking-wider">
                Availability
              </div>
              <h2 class="font-serif text-3xl font-bold text-slate-900 tracking-tight">
                Office Operating Hours
              </h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                We are open for consultations and client appointments during standard weekday hours.
              </p>
              <div class="p-4 rounded-xl bg-white border border-slate-200 text-xs text-slate-600 flex items-center gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0" />
                <span>Timezone: America/Phoenix (MST)</span>
              </div>
            </div>

            <div class="md:col-span-7 bg-white rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-xs">
              <div class="space-y-3">
                <div 
                  v-for="item in hoursList" 
                  :key="item.day"
                  class="flex items-center justify-between py-2.5 px-3 rounded-lg transition-colors"
                  :class="todayDayName === item.day ? 'bg-amber-50 font-semibold border border-amber-200/60' : 'border-b border-slate-100'"
                >
                  <div class="flex items-center gap-2">
                    <span class="text-sm text-slate-900">{{ item.day }}</span>
                    <span v-if="todayDayName === item.day" class="text-[10px] px-2 py-0.5 rounded-full bg-amber-200 text-amber-900 uppercase tracking-wide">
                      Today
                    </span>
                  </div>
                  <span class="text-sm" :class="item.isClosed ? 'text-slate-400 font-normal' : 'text-slate-700'">
                    {{ item.schedule }}
                  </span>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 md:py-24 bg-white border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                Visit Us
              </div>
              <h2 class="font-serif text-3xl font-bold text-slate-900 tracking-tight">
                Office Location
              </h2>

              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Full Address</h4>
                    <p class="text-slate-600 text-sm mt-0.5">{{ formattedAddress }}</p>
                    <p class="text-xs text-slate-500 mt-1">Located in {{ b?.complete_address?.borough || 'South Tempe' }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3" v-if="phone">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Telephone</h4>
                    <a :href="`tel:${phoneTel}`" class="text-slate-700 hover:text-(--brand-ink) text-sm mt-0.5 inline-block">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3" v-if="b?.plus_code">
                  <UIcon name="i-lucide-navigation" class="size-5 text-(--brand-ink) shrink-0 mt-1" />
                  <div>
                    <h4 class="font-semibold text-slate-900 text-sm">Plus Code</h4>
                    <p class="text-slate-600 text-sm mt-0.5">{{ b.plus_code }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100">
                <a 
                  :href="googleMapsLink" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-5 py-3 rounded-xl font-semibold text-white bg-slate-900 hover:bg-slate-800 transition-colors text-sm w-full sm:w-auto"
                >
                  <UIcon name="i-lucide-map" class="size-4 mr-2" />
                  Open in Google Maps
                </a>
              </div>

            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-xs aspect-video bg-slate-100 relative">
                <iframe 
                  v-if="mapIframeUrl"
                  :src="mapIframeUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Reynolds Law Firm Office Location Map"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="flex flex-col items-center justify-center h-full p-8 text-center text-slate-500">
                  <UIcon name="i-lucide-map-pin-off" class="size-8 mb-2" />
                  <p class="text-sm">{{ formattedAddress }}</p>
                </div>
              </div>
            </div>

          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 md:py-24 bg-slate-50 border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          
          <div class="text-center space-y-4">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-200 text-slate-800 text-xs font-semibold uppercase tracking-wider">
              Common Questions
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, index) in faqItems" 
              :key="index"
              class="group bg-white rounded-xl border border-slate-200/80 overflow-hidden shadow-xs"
            >
              <summary class="flex items-center justify-between p-5 cursor-pointer font-serif font-semibold text-slate-900 text-lg group-open:border-b group-open:border-slate-100">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <div class="p-5 text-slate-600 text-sm leading-relaxed bg-slate-50/50">
                {{ item.a }}
              </div>
            </details>
          </div>

        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-16 md:py-24 bg-white border-t border-slate-200/60 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Contact Direct Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-slate-100 text-slate-700 text-xs font-semibold uppercase tracking-wider">
                Get In Touch
              </div>
              <h2 class="font-serif text-3xl font-bold text-slate-900 tracking-tight">
                Contact Our Office
              </h2>
              <p class="text-slate-600 leading-relaxed text-sm">
                Have a legal question or need representation for a family law matter? Reach out to schedule a consultation with our Tempe office.
              </p>

              <div class="space-y-4 pt-4 border-t border-slate-100">
                
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-center gap-4" v-if="phone">
                  <div class="size-10 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-500 uppercase">Call Directly</div>
                    <a :href="`tel:${phoneTel}`" class="font-semibold text-slate-900 hover:underline text-base">
                      {{ phone }}
                    </a>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-center gap-4">
                  <div class="size-10 rounded-lg bg-slate-200 text-slate-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-500 uppercase">Office Location</div>
                    <div class="text-sm font-medium text-slate-800">{{ formattedAddress }}</div>
                  </div>
                </div>

                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200/80 flex items-center gap-4">
                  <div class="size-10 rounded-lg bg-slate-200 text-slate-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-500 uppercase">Office Hours</div>
                    <div class="text-sm font-medium text-slate-800">Monday &ndash; Friday: 9:00 AM &ndash; 4:00 PM</div>
                  </div>
                </div>

              </div>
            </div>

            <!-- Client Contact Form -->
            <div class="lg:col-span-7 bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-xs">
              <h3 class="font-serif font-bold text-xl text-slate-900 mb-2">
                Send an Online Message
              </h3>
              <p class="text-slate-600 text-sm mb-6">
                Fill out the form below to draft your consultation inquiry directly to our office.
              </p>

              <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="form-website">Website</label>
                  <input id="form-website" v-model="formState.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="form-name" class="block text-sm font-semibold text-slate-800 mb-1">
                    Full Name <span class="text-red-500">*</span>
                  </label>
                  <input 
                    id="form-name" 
                    v-model="formState.name"
                    type="text" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand-ink) focus:border-transparent text-sm"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'err-name' : undefined"
                  />
                  <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1">
                    {{ formErrors.name }}
                  </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="form-email" class="block text-sm font-semibold text-slate-800 mb-1">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      id="form-email" 
                      v-model="formState.email"
                      type="email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand-ink) focus:border-transparent text-sm"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'err-email' : undefined"
                    />
                    <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <div>
                    <label for="form-phone" class="block text-sm font-semibold text-slate-800 mb-1">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input 
                      id="form-phone" 
                      v-model="formState.phone"
                      type="tel" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand-ink) focus:border-transparent text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label for="form-message" class="block text-sm font-semibold text-slate-800 mb-1">
                    Brief Description of Legal Matter <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="form-message" 
                    v-model="formState.message"
                    rows="4" 
                    required 
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-lg border border-slate-300 bg-white text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand-ink) focus:border-transparent text-sm"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'err-message' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="err-message" class="text-xs text-red-600 mt-1">
                    {{ formErrors.message }}
                  </p>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full sm:w-auto px-6 py-3 rounded-lg text-white font-semibold bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm shadow-xs disabled:opacity-50"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Prepare Email Message' }}
                  </button>
                  <p class="text-xs text-slate-500 mt-2">
                    This form opens your email app with your message pre-filled ready to send.
                  </p>
                </div>

                <!-- Feedback Banner -->
                <div 
                  v-if="formFeedback" 
                  aria-live="polite" 
                  class="p-4 rounded-lg text-sm border mt-4"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-900 border-emerald-200' : 'bg-red-50 text-red-900 border-red-200'"
                >
                  {{ formFeedback }}
                </div>

              </form>

            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-8 border-b border-slate-800">
          
          <div class="space-y-3">
            <h3 class="font-serif font-bold text-lg text-white">{{ title }}</h3>
            <p class="text-xs text-slate-400 leading-relaxed">
              Family law legal representation, divorce counsel, and estate planning in Tempe, Arizona.
            </p>
          </div>

          <div>
            <h4 class="font-semibold text-white mb-3 text-xs uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white">About the Firm</a></li>
              <li><a href="#services" class="hover:text-white">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white">Office Hours</a></li>
              <li><a href="#location" class="hover:text-white">Location Map</a></li>
              <li><a href="#faq" class="hover:text-white">FAQ</a></li>
            </ul>
          </div>

          <div>
            <h4 class="font-semibold text-white mb-3 text-xs uppercase tracking-wider">Office Details</h4>
            <ul class="space-y-2 text-xs">
              <li class="text-slate-300">{{ formattedAddress }}</li>
              <li v-if="phone">
                <a :href="`tel:${phoneTel}`" class="hover:text-white">{{ phone }}</a>
              </li>
              <li>Mon &ndash; Fri: 9:00 AM &ndash; 4:00 PM</li>
            </ul>
          </div>

          <div>
            <h4 class="font-semibold text-white mb-3 text-xs uppercase tracking-wider">Accessibility</h4>
            <p class="text-xs text-slate-400 leading-relaxed">
              Our office features wheelchair accessible entrance, parking lot, and restroom.
            </p>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>{{ category }} &bull; Tempe, AZ</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div 
      v-if="phone" 
      class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3"
    >
      <a 
        :href="`tel:${phoneTel}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-white font-semibold bg-(--brand) hover:bg-(--brand-dark) text-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Office</span>
      </a>
      <a 
        :href="googleMapsLink"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-xl text-slate-700 bg-slate-100 hover:bg-slate-200 font-semibold text-sm"
      >
        <UIcon name="i-lucide-map-pin" class="size-4 text-slate-500" />
        <span>Directions</span>
      </a>
    </div>

  </div>
</template>
