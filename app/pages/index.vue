<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.05466729999999,
  title: "Happy Teeth The Dental Surgery",
  categories: ["Doctor"],
  category: "Doctor",
  address: "V373+JV7 Happy Teeth The Dental Surgery, SMCHS Block A Sindhi Muslim CHS (SMCHS), Karachi, Pakistan",
  open_hours: {
    Friday: ["9:30 AM–6 PM"],
    Monday: ["9:30 AM–6 PM"],
    Saturday: ["9:30 AM–6 PM"],
    Sunday: ["Closed"],
    Thursday: ["9:30 AM–6 PM"],
    Tuesday: ["9:30 AM–6 PM"],
    Wednesday: ["9:30 AM–6 PM"]
  },
  phone: "+92 21 34535558",
  review_count: 15,
  review_rating: 3.6,
  latitude: 24.864049899999998,
  timezone: "Asia/Karachi",
  complete_address: {
    borough: "SMCHS Block A Sindhi Muslim CHS (SMCHS)",
    street: "V373+JV7",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Asim Anwar Siddiqui",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUQVf2t7LFA97dSGpsgmSROeMzEE1RFFZJ4NdaTcodJSGzCP0tDqA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Dr. Zia is an excellent dentist. He has good knowledge and command on his work. He make sure that his patients are comfortable and the work done is of top quality. I highly recommend Happy Teeth.",
      When: "9 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21aMFFVcGtiVkZYYlhOTVRraExSWGxNTkdkRVJrRRAB",
      published_at: "2026-02-25T16:44:47.74245Z"
    },
    {
      Name: "Hamadss12",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWddWWSdsP8OUJ2GfAA9Qn7PaHPyOEHiGGHLBjXhPn0rdyUo59c=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "I having been visiting this dentist for 5 years. I had braces and removed 2 teeth. He's a brilliant dentist I have no idea why there are any negative comments. You're going to a dentist of course there will be some pain. The only minor complaint I have is that when I got my retainers I wasn't told exactly how they were supposed to fit but even that hasn't led to any issues.",
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnTUNneE1qRmpBRRAB",
      published_at: "2025-02-14T06:12:13.332182Z"
    },
    {
      Name: "T A",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLD5OwxFd42O_qOGg5xtr1eMMInJHxgnaK7FcxLGpYTOCRDbDI=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Dr Shahzad is a.brillant doctor and always looking for ways to save your teeth. He is highly recommended.",
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUR2M0tDTzZRRRAB",
      published_at: "2024-12-18T12:25:22.483906Z"
    }
  ]
})

useSeoMeta({
  title: `${b.value?.title || 'Happy Teeth'} | Dental Care in ${b.value?.complete_address?.city || 'Karachi'}`,
  description: `Professional dental care and surgery services in ${b.value?.complete_address?.borough || b.value?.complete_address?.city || 'Karachi'}. Patient-focused treatments with experienced practitioners.`,
  ogTitle: `${b.value?.title || 'Happy Teeth'} | Dental Care`,
  ogDescription: `Professional dental care and surgery services in ${b.value?.complete_address?.city || 'Karachi'}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Happy Teeth'}`,
  twitterDescription: `Professional dental care and surgery services.`
})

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

const currentYear = new Date().getFullYear()
const mobileMenuOpen = ref(false)

const todayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = b.value?.timezone || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

const servicesList = [
  { name: 'Comprehensive Dental Exams', desc: 'Routine checkups, digital diagnostics, and preventative care tailored to your oral health needs.' },
  { name: 'Restorative Treatments', desc: 'Crowns, bridges, and fillings designed to restore function and maintain natural aesthetics.' },
  { name: 'Orthodontic Care', desc: 'Braces and retention solutions to align teeth properly and improve your bite.' },
  { name: 'Tooth Extractions & Surgery', desc: 'Safe and careful surgical procedures performed with patient comfort as a primary focus.' }
]

const faqs = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 9:30 AM to 6:00 PM. We are closed on Sundays.'
  },
  {
    q: 'Where is the clinic located?',
    a: `Our clinic is located at ${b.value?.complete_address?.borough || ''} ${b.value?.complete_address?.city || 'Karachi'}, Pakistan.`
  },
  {
    q: 'How can I schedule an appointment?',
    a: `You can easily book an appointment by calling us directly at ${b.value?.phone || '+92 21 34535558'}.`
  },
  {
    q: 'What services do you provide?',
    a: 'We provide general dental examinations, restorative treatments, orthodontic solutions, and surgical procedures including extractions.'
  }
]

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')
const formSuccessMessage = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (formWebsite.value) {
    formStatus.value = 'success'
    formSuccessMessage.value = 'Your message has been processed.'
    return
  }

  const name = formName.value.trim().replace(/\s+/g, ' ')
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim().replace(/\s+/g, ' ')

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (max 100 characters).'
    formStatus.value = 'error'
    return
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email || !emailRegex.test(email) || email.length > 254) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }

  if (phone && phone.length > 30) {
    formError.value = 'Phone number is too long (max 30 characters).'
    formStatus.value = 'error'
    return
  }

  if (!message || message.length > 2000) {
    formError.value = 'Please provide a message (max 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'info@happyteeth.example' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
    formSuccessMessage.value = `Your email app should have opened with your message ready. If it did not, please contact us directly at ${recipientEmail} or call ${b.value?.phone || ''}.`
  } catch {
    formStatus.value = 'error'
    formError.value = 'Unable to open email application. Please contact us via phone.'
  }
}
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-teal-100 selection:text-teal-900 antialiased [--brand:#0d9488] [--brand-dark:#0f766e] [--brand-soft:#f0fdfa] [--brand-ink:#115e59]" style="scroll-behavior: smooth;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full bg-white/95 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 font-semibold text-lg text-zinc-900 tracking-tight">
          <span class="size-9 rounded-xl bg-(--brand) text-white flex items-center justify-center font-bold text-lg shadow-xs">
            {{ (b?.title || 'H')[0] }}
          </span>
          <span class="truncate max-w-[220px] sm:max-w-sm">{{ b?.title || 'Happy Teeth' }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call Now
          </a>
          <a v-else href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs">
            Contact Us
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile navigation menu -->
      <div v-show="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <div class="pt-2">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full flex items-center justify-center px-4 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs">
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-24 md:py-32 overflow-hidden bg-gradient-to-b from-teal-50/60 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" />
                Professional {{ b?.category || 'Dental Care' }}
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Happy Teeth The Dental Surgery' }}
              </h1>
              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Committed to delivering attentive, quality dental care and reliable surgical treatments in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}.
              </p>
              
              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start gap-3 pt-1">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-zinc-900">{{ b.review_rating }} / 5.0</span>
                <span v-if="b?.review_count" class="text-sm text-zinc-500">({{ b.review_count }} verified reviews)</span>
              </div>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-sm">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  Call {{ b.phone }}
                </a>
                <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-zinc-700 bg-white hover:bg-zinc-50 border border-zinc-300 transition-all shadow-xs">
                  Send Enquiry
                </a>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl bg-zinc-900 p-8 text-white shadow-xl overflow-hidden border border-zinc-800">
                <div class="absolute -right-12 -bottom-12 size-64 bg-teal-500/10 rounded-full blur-3xl pointer-events-none"></div>
                <div class="relative z-10 space-y-6">
                  <div class="flex items-center justify-between border-b border-zinc-800 pb-4">
                    <span class="text-sm font-medium text-teal-400 uppercase tracking-wider">Practice Highlights</span>
                    <span class="inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium bg-teal-950 text-teal-300">Open This Week</span>
                  </div>
                  
                  <div class="space-y-4">
                    <div class="flex items-start gap-3">
                      <div class="p-2 rounded-lg bg-teal-950/80 text-teal-400 mt-0.5">
                        <UIcon name="i-lucide-map-pin" class="size-5" />
                      </div>
                      <div>
                        <p class="text-xs text-zinc-400">Location</p>
                        <p class="text-sm font-medium text-zinc-100">{{ b?.complete_address?.borough || b?.address || 'Karachi, Pakistan' }}</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <div class="p-2 rounded-lg bg-teal-950/80 text-teal-400 mt-0.5">
                        <UIcon name="i-lucide-clock" class="size-5" />
                      </div>
                      <div>
                        <p class="text-xs text-zinc-400">Working Hours</p>
                        <p class="text-sm font-medium text-zinc-100">Mon–Sat: 9:30 AM – 6:00 PM</p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <div class="p-2 rounded-lg bg-teal-950/80 text-teal-400 mt-0.5">
                        <UIcon name="i-lucide-shield-check" class="size-5" />
                      </div>
                      <div>
                        <p class="text-xs text-zinc-400">Specialization</p>
                        <p class="text-sm font-medium text-zinc-100">{{ b?.category || 'Doctor / Dental Surgery' }}</p>
                      </div>
                    </div>
                  </div>

                  <div class="pt-2">
                    <a href="#location" class="w-full inline-flex items-center justify-center py-2.5 px-4 rounded-xl text-sm font-medium bg-zinc-800 hover:bg-zinc-700 text-zinc-200 transition-colors">
                      View Map & Directions
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-200 bg-zinc-50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-zinc-900">{{ b?.review_rating || '3.6' }}</p>
              <p class="text-xs sm:text-sm text-zinc-600 font-medium">Average Patient Rating</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-zinc-900">{{ b?.review_count || '15' }}+</p>
              <p class="text-xs sm:text-sm text-zinc-600 font-medium">Verified Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-zinc-900">6 Days</p>
              <p class="text-xs sm:text-sm text-zinc-600 font-medium">Weekly Availability</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-bold text-zinc-900">Expert</p>
              <p class="text-xs sm:text-sm text-zinc-600 font-medium">Dental Surgeons</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-50 text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Dedicated to Patient Comfort and Oral Health Excellence
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                {{ b?.title || 'Happy Teeth The Dental Surgery' }} provides dependable dental and surgical treatments in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}. Led by knowledgeable practitioners, our clinic places priority on patient comfort, careful diagnosis, and top-quality restorative procedures.
              </p>
              <p class="text-base text-zinc-600 leading-relaxed">
                Reviewers consistently highlight our practitioners' command over clinical procedures, dedication to saving natural teeth when possible, and commitment to maintaining a supportive environment throughout your treatment journey.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-4 rounded-2xl bg-zinc-50 border border-zinc-200">
                  <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-check-circle-2" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Experienced Doctors</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Knowledgeable care with rigorous attention to detail.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-4 rounded-2xl bg-zinc-50 border border-zinc-200">
                  <div class="p-2 rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-shield-check" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900 text-sm">Patient Focused</h3>
                    <p class="text-xs text-zinc-500 mt-0.5">Focusing on comfort and long-term dental preservation.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="relative rounded-3xl bg-teal-900/5 border border-teal-900/10 p-8 sm:p-12 overflow-hidden">
                <div class="space-y-6">
                  <h3 class="text-xl font-bold text-zinc-900">Clinic Information at a Glance</h3>
                  <div class="space-y-4 text-sm text-zinc-700">
                    <div class="flex items-center justify-between py-3 border-b border-zinc-200">
                      <span class="font-medium text-zinc-500">Primary Category</span>
                      <span class="font-semibold text-zinc-900">{{ b?.category || 'Doctor' }}</span>
                    </div>
                    <div class="flex items-center justify-between py-3 border-b border-zinc-200">
                      <span class="font-medium text-zinc-500">City / Region</span>
                      <span class="font-semibold text-zinc-900">{{ b?.complete_address?.city || 'Karachi' }}</span>
                    </div>
                    <div class="flex items-center justify-between py-3 border-b border-zinc-200">
                      <span class="font-medium text-zinc-500">Area</span>
                      <span class="font-semibold text-zinc-900">{{ b?.complete_address?.borough || 'SMCHS' }}</span>
                    </div>
                    <div class="flex items-center justify-between py-3">
                      <span class="font-medium text-zinc-500">Contact Number</span>
                      <span class="font-semibold text-zinc-900">{{ b?.phone || 'Available' }}</span>
                    </div>
                  </div>
                  <div class="pt-2">
                    <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full inline-flex items-center justify-center px-5 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs">
                      <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                      Contact Practice
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Clinical Offerings
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Professional Dental Services
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              We provide essential dental and surgical care designed to maintain your oral health and restore your smile.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(service, idx) in servicesList" :key="idx" class="bg-white rounded-3xl p-8 border border-zinc-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
                {{ idx + 1 }}
              </div>
              <h3 class="text-lg font-bold text-zinc-900">{{ service.name }}</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Patient Feedback Highlights
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Why Patients Trust Happy Teeth
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                Based on verified patient feedback, our practice is recognized for skilled dental work, patient reassurance, and effective treatments.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs">
                  Book an Appointment
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-base">Experienced Practitioners</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Reviewers mention doctors who have solid knowledge and strong command over clinical procedures.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-base">Patient Comfort</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Particular emphasis is placed on making sure patients feel supported and comfortable during treatments.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-base">Long-Term Care</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Many patients report multi-year relationships with regular visits for ongoing dental needs.
                </p>
              </div>

              <div class="p-6 rounded-3xl bg-zinc-50 border border-zinc-200 space-y-3">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center">
                  <UIcon name="i-lucide-shield-alert" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-base">Tooth Preservation</h3>
                <p class="text-sm text-zinc-600 leading-relaxed">
                  Practitioners are noted for looking for ways to save natural teeth whenever possible.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Ready to Take Care of Your Smile?</h2>
          <p class="text-lg text-teal-100 max-w-2xl mx-auto">
            Contact us today to schedule your consultation or discuss your dental care requirements with our team.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-(--brand) bg-white hover:bg-teal-50 transition-all shadow-sm">
              <UIcon name="i-lucide-phone" class="size-5 mr-2" />
              Call {{ b.phone }}
            </a>
            <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-teal-900/40 hover:bg-teal-900/60 border border-white/20 transition-all">
              Send Enquiry Message
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Selected Reviews
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              Read authentic feedback from patients who have visited our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in (b?.user_reviews || [])" :key="rev.review_id || idx" class="bg-white rounded-3xl p-8 border border-zinc-200 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ rev.When || 'Recent' }}</span>
                </div>
                <p class="text-sm text-zinc-700 leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-100">
                <div class="size-10 rounded-full bg-teal-100 text-(--brand-ink) font-semibold flex items-center justify-center text-sm overflow-hidden">
                  <img v-if="rev.ProfilePicture" :src="rev.ProfilePicture" :alt="rev.Name" referrerpolicy="no-referrer" class="size-full object-cover" @error="($event.target as HTMLElement).style.display = 'none'" />
                  <span v-else>{{ (rev.Name || 'P')[0] }}</span>
                </div>
                <div>
                  <h3 class="text-sm font-semibold text-zinc-900">{{ rev.Name || 'Patient' }}</h3>
                  <p class="text-xs text-zinc-500">Verified Google Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Schedule & Availability
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                We are open six days a week to accommodate your dental care needs. Please call ahead to confirm your visit or book an appointment.
              </p>
              <div class="pt-2">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs">
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                  Call to Schedule
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-zinc-50 rounded-3xl p-8 border border-zinc-200 shadow-xs">
                <div class="space-y-4">
                  <div
                    v-for="(hoursList, day) in (b?.open_hours || {})"
                    :key="day"
                    class="flex items-center justify-between py-3.5 border-b border-zinc-200/60 last:border-0"
                    :class="{ 'bg-teal-50/80 px-4 rounded-xl -mx-4': todayName === day }"
                  >
                    <div class="flex items-center gap-2">
                      <span class="font-semibold text-zinc-900 text-sm sm:text-base">{{ day }}</span>
                      <span v-if="todayName === day" class="text-xs font-medium px-2 py-0.5 rounded-full bg-(--brand-soft) text-(--brand-ink)">Today</span>
                    </div>
                    <span class="text-sm font-medium" :class="hoursList[0] === 'Closed' ? 'text-rose-600 font-semibold' : 'text-zinc-700'">
                      {{ hoursList.join(', ') }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Find Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Our Location
              </h2>
              <p class="text-base sm:text-lg text-zinc-600 leading-relaxed">
                {{ b?.address || 'SMCHS Block A Sindhi Muslim CHS (SMCHS), Karachi, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="p-2.5 rounded-xl bg-white border border-zinc-200 text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500">Phone</p>
                    <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-zinc-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="p-2.5 rounded-xl bg-white border border-zinc-200 text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500">Area</p>
                    <p class="text-sm font-semibold text-zinc-900">{{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}</p>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="b?.link || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b?.address || 'Happy Teeth The Dental Surgery Karachi')}`"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden border border-zinc-200 shadow-sm bg-white h-[400px]">
                <iframe
                  title="Clinic Location Map"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=&q=${encodeURIComponent(b?.address || 'Happy Teeth The Dental Surgery Karachi')}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Got Questions?
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-base sm:text-lg text-zinc-600">
              Find quick answers about our operating hours, location, and services.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqs" :key="idx" class="group bg-zinc-50 rounded-2xl p-6 border border-zinc-200 transition-all open:bg-white open:shadow-sm">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 text-base list-none">
                {{ faq.q }}
                <span class="ml-4 transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-zinc-50 border-t border-zinc-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Get In Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 tracking-tight">
                Contact Our Practice
              </h2>
              <p class="text-base text-zinc-600 leading-relaxed">
                Have questions about our dental services or need to schedule a consultation? Reach out to us via phone or use the enquiry form.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="p-3 rounded-xl bg-white border border-zinc-200 text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500">Call Us</p>
                    <a :href="`tel:${b.phone}`" class="text-base font-bold text-zinc-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="p-3 rounded-xl bg-white border border-zinc-200 text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-zinc-500">Location</p>
                    <p class="text-sm font-medium text-zinc-900">{{ b?.complete_address?.borough || b?.address || 'Karachi, Pakistan' }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white rounded-3xl p-8 sm:p-10 border border-zinc-200 shadow-sm">
                <h3 class="text-xl font-bold text-zinc-900 mb-6">Send an Enquiry</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-semibold text-zinc-900">Your Name <span class="text-rose-500">*</span></label>
                    <input
                      type="text"
                      id="name"
                      v-model="formName"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="Enter your full name"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-zinc-900">Email Address <span class="text-rose-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="formEmail"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                        placeholder="you@example.com"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="phone" class="block text-sm font-semibold text-zinc-900">Phone Number (Optional)</label>
                      <input
                        type="tel"
                        id="phone"
                        v-model="formPhone"
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                        placeholder="+92 ..."
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-zinc-900">Message <span class="text-rose-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="formMessage"
                      required
                      maxlength="2000"
                      rows="4"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-transparent text-sm"
                      placeholder="How can we assist you with your dental care?"
                    ></textarea>
                  </div>

                  <div v-if="formError" class="p-3 rounded-xl bg-rose-50 text-rose-700 text-sm font-medium" aria-live="polite">
                    {{ formError }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-900 text-sm font-medium space-y-1" aria-live="polite">
                    <p class="font-semibold">Email application prepared successfully.</p>
                    <p class="text-xs text-teal-700">{{ formSuccessMessage }}</p>
                  </div>

                  <div>
                    <button
                      type="submit"
                      class="w-full flex items-center justify-center px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-sm"
                    >
                      <UIcon name="i-lucide-send" class="size-4 mr-2" />
                      Send Enquiry via Email App
                    </button>
                    <p class="text-xs text-zinc-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 pb-12 border-b border-zinc-800">
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-2 text-white font-bold text-lg">
              <span class="size-8 rounded-xl bg-(--brand) text-white flex items-center justify-center text-base">
                {{ (b?.title || 'H')[0] }}
              </span>
              <span>{{ b?.title || 'Happy Teeth The Dental Surgery' }}</span>
            </div>
            <p class="text-sm text-zinc-400 leading-relaxed max-w-sm">
              Professional dental care and surgery services in {{ b?.complete_address?.city || 'Karachi' }}. Committed to patient comfort and oral health.
            </p>
          </div>

          <div class="md:col-span-3 space-y-4">
            <h4 class="text-white font-semibold text-sm">Quick Links</h4>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-4">
            <h4 class="text-white font-semibold text-sm">Contact & Hours</h4>
            <div class="space-y-2 text-sm text-zinc-400">
              <p v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></p>
              <p>Location: {{ b?.complete_address?.borough || b?.address || 'Karachi, Pakistan' }}</p>
              <p>Hours: Mon–Sat: 9:30 AM – 6:00 PM</p>
            </div>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500">
          <p>&copy; {{ currentYear }} {{ b?.title || 'Happy Teeth The Dental Surgery' }}. All rights reserved.</p>
          <p class="mt-2 sm:mt-0">Professional Dental Care Services</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Practice
      </a>
      <a
        href="#contact"
        class="flex-1 inline-flex items-center justify-center py-3 px-4 rounded-xl text-sm font-semibold text-zinc-700 bg-zinc-100 hover:bg-zinc-200 transition-colors"
      >
        <UIcon name="i-lucide-mail" class="size-4 mr-2" />
        Enquire
      </a>
    </div>
  </div>
</template>
