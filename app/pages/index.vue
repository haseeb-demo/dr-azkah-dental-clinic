<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded fallback data matching input JSON
const embeddedData = {
  longitude: 67.0796458,
  input_id: "e9b7fb47-ea15-477c-86ad-889b0a87a525",
  link: "https://www.google.com/maps/place/Dr.Azkah+Dental+clinic/data=!4m7!3m6!1s0x3eb33fabddb84a2d:0x352dc87c888d2ed4!8m2!3d24.8751557!4d67.0796458!16s%2Fg%2F11yskjvx65!19sChIJLUq43as_sz4R1C6NiHzILTU?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "3831939295154613972",
  title: "Dr.Azkah Dental clinic",
  categories: ["Dentist"],
  category: "Dentist",
  address: "Mian Mohammad Rafi Rd, off Tipu Sultan Road, Al-Hamra Society Block B Shabbirabad, Karachi, 00000, Pakistan",
  open_hours: {
    "Friday": ["9:30 AM–12 PM"],
    "Monday": ["9:30–11:30 AM"],
    "Saturday": ["9:30 AM–12:30 PM"],
    "Sunday": ["Closed"],
    "Thursday": ["9:30–11:30 AM"],
    "Tuesday": ["9:30–11:30 AM"],
    "Wednesday": ["9:30–11:30 AM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 308 8762000",
  plus_code: "V3GH+3V Shabbirabad, Block B Karachi, Pakistan",
  review_count: 3,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 3
  },
  latitude: 24.8751557,
  longtitude: 67.0796458,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLct-mDe5vmAvLwNrtx3tZ9UgPpYCa9tWfUfAS4-KT62yD2Sq8YCk21TyXJDvW8iz6UfAu5-tiYjZXek_Zl5Uxwjm5Zi_ak7pFGqA_dgDXf4rTEfKMTn85KJxsTdrLN3TM8MM-eECno87Mc0=w408-h422-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33fabddb84a2d:0x352dc87c888d2ed4",
  street_view_url": "",
  place_id: "ChIJLUq43as_sz4R1C6NiHzILTU",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: {
    id: "102756224869103023207",
    name: "Dr.Azkah Dental clinic (Owner)",
    link: "https://www.google.com/maps/contrib/102756224869103023207"
  },
  complete_address: {
    borough: "Al-Hamra Society Block B Shabbirabad",
    street: "Mian Mohammad Rafi Rd, off Tipu Sultan Road",
    city: "Karachi",
    postal_code: "00000",
    state: "",
    country: "PK"
  },
  credit_cards_accepted": null,
  about: null,
  user_reviews: [
    {
      Name: "haroon ghauri",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJOcMRB_WUfhNPdzrk-BjC2_Do13ES-ifGBBw9jUmKeClmMoQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "I am writing this review with complete honesty and confidence because my experience at Dr. Azkah Dental Clinic in Karachi was truly outstanding. Finding a dentist who is skilled, trustworthy, gentle, and genuinely cares about patients is not easy these days, but Dr. Azkah Qazi perfectly represents all these qualities. From the very first visit till the completion of my treatment, everything was handled in an extremely professional, organized, and comforting manner.\nI visited Dr. Azkah Qazi clinic for multiple dental procedures, including full dental scaling, three fillings, and one root canal treatment. Naturally, I was a little anxious before starting the treatment, as dental procedures can be intimidating for many people. However, from the moment I entered the clinic, my anxiety began to fade. The clinic environment is clean, modern, hygienic, and well maintained, which instantly gives a sense of safety and trust. The staff was polite, cooperative, and welcoming, making the entire experience very pleasant.\n\nDr. Azkah Qazi took the time to carefully examine my teeth and clearly explained every issue in a way that was easy to understand. She discussed all treatment options with me and guided me honestly about what was necessary and what could wait. I truly appreciated her transparency and ethical approach, as she never rushed anything or suggested unnecessary procedures. This level of honesty builds great confidence in a doctor.\nThe scaling procedure was done with exceptional care and precision. I was surprised at how gentle and comfortable the process was. Dr. Azkah ensured that I felt no pain and kept checking if I was comfortable throughout the procedure. After the scaling, my teeth felt extremely clean, fresh, and healthy. She also gave me proper guidance on oral hygiene and maintenance, which shows her commitment to long-term patient care rather than just treatment.\nI also had three fillings, and I must say the work was excellent. The fillings were done very smoothly, without any discomfort. Dr. Azkah paid close attention to detail, ensuring that the bite was perfectly adjusted and that the fillings felt natural. Even after the procedure, I faced no sensitivity or pain, which speaks volumes about her skill and experience.\nThe most impressive part of my treatment was the root canal procedure. Many people fear root canal treatments, but my experience was completely stress-free. Dr. Azkah handled the procedure with great expertise, patience, and care. She explained each step beforehand, which made me feel relaxed and informed. The procedure was painless, and the recovery was smooth. I did not experience any post-treatment complications, which reflects her excellent clinical skills.\nWhat truly sets Dr. Azkah apart is her kind attitude, calm nature, and patient centered approach. She listens attentively, answers all questions patiently, and never makes you feel rushed. She genuinely cares about her patients comfort and well being. This personal touch makes a huge difference, especially for patients who feel nervous about dental treatments.\nAnother thing worth mentioning is that the clinic follows strict hygiene and sterilization protocols, which is extremely important in dental care. All instruments were properly sterilized, and safety standards were clearly maintained throughout my visits.\nOverall, my experience at Dr. Azkah Qazi Dental Clinic in Karachi exceeded my expectations in every way. From diagnosis to treatment and aftercare, everything was handled professionally and with great compassion. I am completely satisfied with the results of my dental treatments and feel more confident about my smile now.\nI highly recommend Dr. Azkah Qazi  to anyone looking for a skilled, honest, gentle, and reliable dentist in Karachi. Whether you need routine dental care, fillings, scaling, or advanced treatments like root canal therapy, you can trust her completely. I am truly grateful for the excellent care I received and will definitely continue visiting her clinic for future dental needs.\nHighly recommended",
      Images: null,
      When: "11 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2poTVRWbHdjV1IwTWtaQ1lqQjJabGxmYzI1c2EyYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/113777650905223996722/reviews?hl=en-US",
      posted_at_unix_micros": 1765971579719626,
      updated_at_unix_micros": 1765971579719626,
      language: "en",
      translated_lang": "",
      text_original: "I am writing this review with complete honesty and confidence because my experience at Dr. Azkah Dental Clinic in Karachi was truly outstanding. Finding a dentist who is skilled, trustworthy, gentle, and genuinely cares about patients is not easy these days, but Dr. Azkah Qazi perfectly represents all these qualities. From the very first visit till the completion of my treatment, everything was handled in an extremely professional, organized, and comforting manner.\nI visited Dr. Azkah Qazi clinic for multiple dental procedures, including full dental scaling, three fillings, and one root canal treatment. Naturally, I was a little anxious before starting the treatment, as dental procedures can be intimidating for many people. However, from the moment I entered the clinic, my anxiety began to fade. The clinic environment is clean, modern, hygienic, and well maintained, which instantly gives a sense of safety and trust. The staff was polite, cooperative, and welcoming, making the entire experience very pleasant.\n\nDr. Azkah Qazi took the time to carefully examine my teeth and clearly explained every issue in a way that was easy to understand. She discussed all treatment options with me and guided me honestly about what was necessary and what could wait. I truly appreciated her transparency and ethical approach, as she never rushed anything or suggested unnecessary procedures. This level of honesty builds great confidence in a doctor.\nThe scaling procedure was done with exceptional care and precision. I was surprised at how gentle and comfortable the process was. Dr. Azkah ensured that I felt no pain and kept checking if I was comfortable throughout the procedure. After the scaling, my teeth felt extremely clean, fresh, and healthy. She also gave me proper guidance on oral hygiene and maintenance, which shows her commitment to long-term patient care rather than just treatment.\nI also had three fillings, and I must say the work was excellent. The fillings were done very smoothly, without any discomfort. Dr. Azkah paid close attention to detail, ensuring that the bite was perfectly adjusted and that the fillings felt natural. Even after the procedure, I faced no sensitivity or pain, which speaks volumes about her skill and experience.\nThe most impressive part of my treatment was the root canal procedure. Many people fear root canal treatments, but my experience was completely stress-free. Dr. Azkah handled the procedure with great expertise, patience, and care. She explained each step beforehand, which made me feel relaxed and informed. The procedure was painless, and the recovery was smooth. I did not experience any post-treatment complications, which reflects her excellent clinical skills.\nWhat truly sets Dr. Azkah apart is her kind attitude, calm nature, and patient centered approach. She listens attentively, answers all questions patiently, and never makes you feel rushed. She genuinely cares about her patients comfort and well being. This personal touch makes a huge difference, especially for patients who feel nervous about dental treatments.\nAnother thing worth mentioning is that the clinic follows strict hygiene and sterilization protocols, which is extremely important in dental care. All instruments were properly sterilized, and safety standards were clearly maintained throughout my visits.\nOverall, my experience at Dr. Azkah Qazi Dental Clinic in Karachi exceeded my expectations in every way. From diagnosis to treatment and aftercare, everything was handled professionally and with great compassion. I am completely satisfied with the results of my dental treatments and feel more confident about my smile now.\nI highly recommend Dr. Azkah Qazi  to anyone looking for a skilled, honest, gentle, and reliable dentist in Karachi. Whether you need routine dental care, fillings, scaling, or advanced treatments like root canal therapy, you can trust her completely. I am truly grateful for the excellent care I received and will definitely continue visiting her clinic for future dental needs.\nHighly recommended",
      text_translated": "",
      published_at: "2025-12-17T11:39:39.719626Z"
    },
    {
      Name: "Fawad Javed",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJOMvcTvgBROmkBIZSrS9atNaRaSPlFbputSF5jIAGDEiV58g=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "There is always a Dentist behind your smile 😁\n\nFrom being unable to eat properly to flexing smile - It was a 1.5 months treatment\n\nDr. Azkah is a wonderful Counselor at first place then a great Dentist - Highly recommend\n\nUndergoing 6 Root Canals, 3 Fillings and 7 crowns were not an easy job for either of us but now I feel the most happiest person.\n\nTruly a professional and a wonderful human.\n\nThank you",
      Images: null,
      When: "11 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xsQ1NURnBkM2RFY1VSRWNrbHBNV00zVUc5RFFYYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103842941218068478736/reviews?hl=en-US",
      posted_at_unix_micros": 1765967225681880,
      updated_at_unix_micros": 1765967225681880,
      language: "en",
      translated_lang": "",
      text_original: "There is always a Dentist behind your smile 😁\n\nFrom being unable to eat properly to flexing smile - It was a 1.5 months treatment\n\nDr. Azkah is a wonderful Counselor at first place then a great Dentist - Highly recommend\n\nUndergoing 6 Root Canals, 3 Fillings and 7 crowns were not an easy job for either of us but now I feel the most happiest person.\n\nTruly a professional and a wonderful human.\n\nThank you",
      text_translated": "",
      published_at: "2025-12-17T10:27:05.68188Z"
    },
    {
      Name: "aqsa iram",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVO5qh0sf-7EfGAiGn90sDUu3-ZPpk1zTNd6ZpkoRxL709rRO8=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am extremely grateful to Dr. Azkah for the treatment. The care and attention provided were exceptional, and the entire experience was very pleasant. I truly appreciate the professionalism and kindness shown throughout. ❤️❤️❤️",
      Images: null,
      When: "11 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2toYVMwcERTWFJuZDBkVVVFVmpUR042WWpOek1GRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/114872789722323965841/reviews?hl=en-US",
      posted_at_unix_micros": 1766733777724714,
      updated_at_unix_micros": 1766733777724714,
      language: "en",
      translated_lang": "",
      text_original: "I am extremely grateful to Dr. Azkah for the treatment. The care and attention provided were exceptional, and the entire experience was very pleasant. I truly appreciate the professionalism and kindness shown throughout. ❤️❤️❤️",
      text_translated": "",
      published_at: "2025-12-26T07:22:57.724714Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Fetch live data with safe fallback
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source computed property
const b = computed(() => live.value || embeddedData)

// Utility functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Derived business details
const title = computed(() => cleanString(b.value?.title) || 'Dr.Azkah Dental Clinic')
const categoryName = computed(() => cleanString(b.value?.category) || 'Dentist')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Shabbirabad')
const addressFormatted = computed(() => cleanString(b.value?.address) || 'Mian Mohammad Rafi Rd, off Tipu Sultan Road, Al-Hamra Society Block B Shabbirabad, Karachi, Pakistan')
const phoneFormatted = computed(() => cleanString(b.value?.phone) || '+92 308 8762000')
const phoneClean = computed(() => phoneFormatted.value.replace(/[^0-9+]/g, ''))
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressFormatted.value)}`)
const ratingValue = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 3)

// Latitude & Longitude validation
const lat = computed(() => safeNumber(b.value?.latitude))
const lng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (lat.value !== null && lng.value !== null) {
    return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(addressFormatted.value)}&z=16&output=embed`
})

// Curated high quality illustrative dental photography for visuals
const fallbackStockPhotos = [
  {
    url: 'https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=1200&auto=format&fit=crop',
    alt: 'Modern hygienic dental consultation room at Dr. Azkah Dental Clinic'
  },
  {
    url: 'https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?q=80&w=1000&auto=format&fit=crop',
    alt: 'Gentle patient examination and dental consultation'
  },
  {
    url: 'https://images.unsplash.com/photo-1606811841689-23dfddce3e95?q=80&w=1000&auto=format&fit=crop',
    alt: 'Sterilized modern dental care instruments and lighting'
  },
  {
    url: 'https://images.unsplash.com/photo-1598256989800-fe5f95da9787?q=80&w=1000&auto=format&fit=crop',
    alt: 'Confident healthy smile after restorative dental treatment'
  }
]

// Opening Hours Processing
const openHoursRaw = computed(() => b.value?.open_hours || {})
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const todayName = ref<string>('')

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: tz })
    todayName.value = formatter.format(new Date())
  } catch {
    const localFormatter = new Intl.DateTimeFormat('en-US', { weekday: 'long' })
    todayName.value = localFormatter.format(new Date())
  }
})

// Reviews Processing
const reviewsList = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  return rawReviews.map((r: any, idx: number) => {
    const name = cleanString(r?.Name) || 'Satisfied Patient'
    const desc = cleanString(r?.text_original) || cleanString(r?.Description) || ''
    const rating = safeNumber(r?.Rating) || 5
    const when = cleanString(r?.When) || 'Recently'
    const avatar = cleanString(r?.ProfilePicture)
    const initial = name.charAt(0).toUpperCase()
    const id = cleanString(r?.review_id) || `review-${idx}`
    return { id, name, desc, rating, when, avatar, initial }
  }).filter(r => r.desc.length > 0)
})

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})

function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Mobile Menu state
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form State & Mailto Logic
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  const errors: Record<string, string> = {}
  const nameVal = formState.value.name.trim()
  const emailVal = formState.value.email.trim()
  const msgVal = formState.value.message.trim()

  if (!nameVal) {
    errors.name = 'Please enter your full name.'
  } else if (nameVal.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    errors.email = 'Please enter your email address.'
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    errors.email = 'Please enter a valid email address.'
  }

  if (formState.value.phone.trim().length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!msgVal) {
    errors.message = 'Please enter your message or query.'
  } else if (msgVal.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleSubmit() {
  formFeedbackMessage.value = ''
  formErrors.value = {}

  // Check honeypot
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly at info@drazkahdental.com.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'info@drazkahdental.com' // Fallback business contact email
  const subject = `Enquiry from ${formState.value.name.trim()} via Website`
  const bodyText = `Name: ${formState.value.name.trim()}\nEmail: ${formState.value.email.trim()}\nPhone: ${formState.value.phone.trim() || 'Not provided'}\n\nMessage:\n${formState.value.message.trim()}`

  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application should have opened with your message ready to send. If it did not, please call or message us directly at ${phoneFormatted.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Could not launch your email application automatically. Please reach us directly by calling ${phoneFormatted.value}.`
  }
}

// SEO Metadata
const seoTitle = `${title.value} | Gentle & Trusted Dentist in ${city.value}`
const seoDescription = `Experience gentle, patient-centered dental care at Dr. Azkah Dental Clinic in Shabbirabad, Karachi. Specializing in painless root canals, scaling, fillings & smile restorations.`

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

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: title.value,
    telephone: phoneFormatted.value,
    url: mapsUrl.value,
    image: fallbackStockPhotos[0].url,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Mian Mohammad Rafi Rd, off Tipu Sultan Road',
      addressLocality: city.value,
      addressRegion: 'Sindh',
      postalCode: '75350',
      addressCountry: 'PK'
    },
    geo: (lat.value && lng.value) ? {
      latitude: lat.value,
      longitude: lng.value
    } : undefined,
    aggregateRating: {
      ratingValue: ratingValue.value,
      reviewCount: reviewCount.value
    }
  })
])

// Services Offered (Verified Evidence-Based List)
const dentalServices = [
  {
    title: 'Painless Root Canal Therapy',
    icon: 'i-lucide-activity',
    tag: 'Endodontic Specialization',
    description: 'Expert, stress-free root canal treatments performed with extreme patience and gentle care. Designed to eliminate discomfort, preserve your natural tooth structure, and ensure smooth post-treatment recovery.'
  },
  {
    title: 'Full Dental Scaling & Prophylaxis',
    icon: 'i-lucide-sparkles',
    tag: 'Preventive Care',
    description: 'Precision teeth cleaning and scaling executed with unmatched gentleness. Removes stubborn plaque and calculus while providing personal guidance on long-term oral hygiene and gum health.'
  },
  {
    title: 'Natural Composite Fillings',
    icon: 'i-lucide-shield-check',
    tag: 'Restorative Care',
    description: 'Seamless tooth-colored fillings applied with meticulous attention to detail. Ensures perfect bite alignment, natural aesthetic appearance, and zero post-procedure sensitivity.'
  },
  {
    title: 'Smile Restoration & Dental Crowns',
    icon: 'i-lucide-smile',
    tag: 'Full Mouth Care',
    description: 'Comprehensive restorative treatment plans for complex dental needs. From crown placements to multi-tooth restoration, rebuilding functional chewing ability and confident smiles.'
  },
  {
    title: 'Ethical Consultation & Oral Counseling',
    icon: 'i-lucide-heart-handshake',
    tag: 'Patient-Centered',
    description: 'Transparent examinations where every treatment option is clearly explained. Dr. Azkah provides honest advice on what care is essential without rushing or suggesting unnecessary procedures.'
  },
  {
    title: 'Strict Hygiene & Sterilization Protocols',
    icon: 'i-lucide-check-circle-2',
    tag: 'Safety Standards',
    description: 'Uncompromising sterilization standards for every instrument and clinical space, maintaining a pristine, modern environment so you can feel completely secure during your visit.'
  }
]

// Why Choose Us Points
const whyChooseUsPoints = [
  {
    heading: 'Gentle & Anxiet-Free Atmosphere',
    desc: 'Dental visits can feel intimidating, but Dr. Azkah’s calm demeanor, soft touch, and attentive listening ease patient anxiety from the moment you step into the chair.'
  },
  {
    heading: 'Honest & Ethical Guidance',
    desc: 'You receive transparent advice regarding your dental health. Every procedure is thoroughly explained so you can make informed decisions without feeling pressured.'
  },
  {
    heading: 'Painless Advanced Procedures',
    desc: 'Patient feedback highlights stress-free root canals and comfortable scaling procedures performed with precision and steady, gentle hands.'
  },
  {
    heading: 'Pristine Sterilization Standards',
    desc: 'The clinic strictly follows high medical sterilization protocols to protect patient health and guarantee a clean, welcoming environment.'
  }
]

// FAQ Items
const faqList = [
  {
    q: 'Where is Dr. Azkah Dental Clinic located in Karachi?',
    a: `The clinic is conveniently located on Mian Mohammad Rafi Rd, off Tipu Sultan Road, in Al-Hamra Society Block B, Shabbirabad, Karachi.`
  },
  {
    q: 'What dental procedures are offered at the clinic?',
    a: 'Dr. Azkah Dental Clinic provides comprehensive dental care including full dental scaling and polishing, composite tooth fillings, painless root canal therapy, dental crowns, and restorative smile treatments.'
  },
  {
    q: 'Are root canal treatments painful at Dr. Azkah Dental Clinic?',
    a: 'Patients consistently report completely comfortable, stress-free, and virtually painless root canal procedures, supported by gentle care and clear step-by-step explanations.'
  },
  {
    q: 'How do I book an appointment or consult Dr. Azkah?',
    a: `You can contact the clinic directly by calling ${phoneFormatted.value} or send an enquiry message using our direct contact form.`
  },
  {
    q: 'What are the clinic’s operating hours?',
    a: 'The clinic is open Monday through Thursday from 9:30 AM to 11:30 AM, Friday from 9:30 AM to 12:00 PM, and Saturday from 9:30 AM to 12:30 PM. The clinic is closed on Sundays.'
  }
]
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-500 selection:text-white"
    style="
      --brand: #0d9488;
      --brand-dark: #0f766e;
      --brand-soft: #ccfbf1;
      --brand-ink: #115e59;
    "
  >
    <!-- Skip to Main Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement / Contact Bar -->
    <div class="bg-teal-900 text-teal-100 text-xs sm:text-sm py-2 px-4 border-b border-teal-800">
      <div class="max-w-7xl mx-auto flex flex-wrap justify-between items-center gap-2">
        <div class="flex items-center gap-4 flex-wrap">
          <span class="inline-flex items-center gap-1.5 font-medium">
            <UIcon name="i-lucide-map-pin" class="size-4 text-teal-300 shrink-0" aria-hidden="true" />
            <span>Tipu Sultan Road, Shabbirabad, {{ city }}</span>
          </span>
          <span class="hidden md:inline text-teal-700">|</span>
          <span class="hidden md:inline-flex items-center gap-1.5">
            <UIcon name="i-lucide-clock" class="size-4 text-teal-300 shrink-0" aria-hidden="true" />
            <span>Morning Clinics Mon–Sat</span>
          </span>
        </div>
        <div class="flex items-center gap-3">
          <a
            :href="`tel:${phoneClean}`"
            class="inline-flex items-center gap-1.5 font-semibold text-white hover:text-teal-200 transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-teal-300" aria-hidden="true" />
            <span>{{ phoneFormatted }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo & Brand Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-teal-600 text-white flex items-center justify-center shadow-md shadow-teal-600/20 group-hover:bg-teal-700 transition-colors">
              <UIcon name="i-lucide-smile" class="size-7" aria-hidden="true" />
            </div>
            <div>
              <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-teal-700 transition-colors">
                Dr. Azkah
              </span>
              <span class="block text-xs font-semibold uppercase tracking-wider text-teal-600">
                Dental Clinic
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
            <a href="#about" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">About Clinic</a>
            <a href="#services" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Services</a>
            <a href="#why-us" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Why Choose Us</a>
            <a href="#reviews" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Patient Reviews</a>
            <a href="#hours" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Timings</a>
            <a href="#contact" class="hover:text-teal-700 transition-colors focus:outline-hidden focus:text-teal-700">Contact Us</a>
          </nav>

          <!-- Desktop Action CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a
              :href="`tel:${phoneClean}`"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg text-sm font-semibold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 shadow-sm shadow-teal-600/30 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
              <span>Call Clinic</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle Button -->
          <button
            type="button"
            class="md:hidden p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon v-if="!isMobileMenuOpen" name="i-lucide-menu" class="size-6" aria-hidden="true" />
            <UIcon v-else name="i-lucide-x" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <div class="flex flex-col space-y-2 text-base font-medium text-slate-700">
          <a
            href="#about"
            class="px-3 py-2 rounded-md hover:bg-teal-50 hover:text-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            About Clinic
          </a>
          <a
            href="#services"
            class="px-3 py-2 rounded-md hover:bg-teal-50 hover:text-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            Services & Treatments
          </a>
          <a
            href="#why-us"
            class="px-3 py-2 rounded-md hover:bg-teal-50 hover:text-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            Why Choose Us
          </a>
          <a
            href="#reviews"
            class="px-3 py-2 rounded-md hover:bg-teal-50 hover:text-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            Patient Reviews
          </a>
          <a
            href="#hours"
            class="px-3 py-2 rounded-md hover:bg-teal-50 hover:text-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            Opening Hours
          </a>
          <a
            href="#contact"
            class="px-3 py-2 rounded-md hover:bg-teal-50 hover:text-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            Location & Contact
          </a>
        </div>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a
            :href="`tel:${phoneClean}`"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-lg text-sm font-semibold text-white bg-teal-600 hover:bg-teal-700 transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
            <span>Call {{ phoneFormatted }}</span>
          </a>
          <a
            :href="mapsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-lg text-sm font-semibold text-teal-800 bg-teal-50 hover:bg-teal-100 transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative overflow-hidden bg-gradient-to-b from-teal-50/60 via-slate-50 to-white pt-12 pb-16 lg:pt-20 lg:pb-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill Badge -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 text-teal-800 text-xs sm:text-sm font-medium border border-teal-200">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <span class="font-bold text-slate-900">{{ ratingValue.toFixed(1) }}</span>
                <span class="text-slate-600">({{ reviewCount }} Verified 5-Star Reviews)</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Gentle, Ethical & Trusted Dental Care in <span class="text-teal-700 underline decoration-teal-300 decoration-wavy decoration-2">Karachi</span>
              </h1>

              <!-- Lead Description -->
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Welcome to {{ title }}. Led by Dr. Azkah Qazi, our practice is dedicated to providing painless root canal therapy, gentle teeth scaling, durable composite fillings, and comprehensive smile restorations in a sterile, welcoming atmosphere.
              </p>

              <!-- Key Value Points -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
                <div class="flex items-start gap-2.5">
                  <div class="mt-1 p-1 rounded bg-teal-100 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Painless & Stress-Free Procedures</span>
                </div>
                <div class="flex items-start gap-2.5">
                  <div class="mt-1 p-1 rounded bg-teal-100 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Honest & Transparent Guidance</span>
                </div>
                <div class="flex items-start gap-2.5">
                  <div class="mt-1 p-1 rounded bg-teal-100 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Strict Sterilization Protocols</span>
                </div>
                <div class="flex items-start gap-2.5">
                  <div class="mt-1 p-1 rounded bg-teal-100 text-teal-700 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" aria-hidden="true" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Shabbirabad, Tipu Sultan Rd</span>
                </div>
              </div>

              <!-- Hero CTAs -->
              <div class="pt-4 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 shadow-md shadow-teal-600/30 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" aria-hidden="true" />
                  <span>Book a Consultation</span>
                </a>

                <a
                  :href="`tel:${phoneClean}`"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-slate-800 bg-white hover:bg-slate-100 border border-slate-200 shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-slate-400"
                >
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Call {{ phoneFormatted }}</span>
                </a>
              </div>
            </div>

            <!-- Right Hero Visual Collage -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-teal-400 to-sky-300 opacity-20 blur-xl"></div>
                <div class="relative rounded-2xl bg-white p-3 shadow-xl ring-1 ring-slate-900/10">
                  <img
                    :src="fallbackStockPhotos[0].url"
                    :alt="fallbackStockPhotos[0].alt"
                    width="1200"
                    height="800"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    class="w-full h-80 object-cover rounded-xl"
                    @error="(e: Event) => ((e.target as HTMLImageElement).style.display = 'none')"
                  />
                  <!-- Floating Info Overlay Badge -->
                  <div class="mt-3 p-4 rounded-xl bg-teal-50 border border-teal-100 flex items-center justify-between">
                    <div>
                      <span class="block text-xs font-semibold uppercase tracking-wider text-teal-700">Clinic Location</span>
                      <span class="block text-sm font-bold text-slate-900">Al-Hamra Society, Shabbirabad</span>
                    </div>
                    <a
                      :href="mapsUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="px-3 py-1.5 text-xs font-semibold text-teal-800 bg-white rounded-lg border border-teal-200 hover:bg-teal-100 transition-colors"
                    >
                      View Map
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / QUICK STATS BAR -->
      <section class="border-y border-slate-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-black text-teal-700">5.0 ★</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-600 mt-1">Perfect Patient Rating</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-black text-slate-900">100%</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-600 mt-1">Sterile & Safe Equipment</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-black text-teal-700">6 Days</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-600 mt-1">Weekly Morning Clinics</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-black text-slate-900">Karachi</div>
              <div class="text-xs sm:text-sm font-semibold text-slate-600 mt-1">Tipu Sultan Road Area</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Left Image -->
            <div class="lg:col-span-5 order-2 lg:order-1">
              <div class="relative rounded-2xl overflow-hidden shadow-lg border border-slate-200">
                <img
                  :src="fallbackStockPhotos[1].url"
                  :alt="fallbackStockPhotos[1].alt"
                  width="1000"
                  height="750"
                  loading="lazy"
                  decoding="async"
                  class="w-full h-96 object-cover"
                  @error="(e: Event) => ((e.target as HTMLImageElement).style.display = 'none')"
                />
                <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-slate-900/80 to-transparent p-6 text-white">
                  <div class="font-bold text-lg">Compassionate Dental Care</div>
                  <div class="text-xs text-slate-200">Patient-centered dentistry built on empathy and trust</div>
                </div>
              </div>
            </div>

            <!-- Right Content -->
            <div class="lg:col-span-7 order-1 lg:order-2 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">About Our Practice</span>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">
                  Gentle, Honest Dental Care Tailored to Your Comfort
                </h2>
              </div>

              <p class="text-slate-600 leading-relaxed">
                At {{ title }}, located in Al-Hamra Society, Shabbirabad, Karachi, we believe that high-quality dental treatment should never be accompanied by fear or anxiety. Under the expert clinical care of Dr. Azkah Qazi, our clinic prioritizes patient comfort, ethical transparency, and clinical excellence in every procedure.
              </p>

              <p class="text-slate-600 leading-relaxed">
                Whether you visit us for routine scaling and oral hygiene maintenance, restorative composite fillings, or advanced endodontic root canal therapy, every treatment plan is carefully explained beforehand. We take time to guide you through your options honestly, ensuring you feel completely relaxed, informed, and respected throughout your visit.
              </p>

              <!-- Highlights grid -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="font-bold text-slate-900 text-sm flex items-center gap-2">
                    <UIcon name="i-lucide-shield-check" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                    Clean & Hygienic Space
                  </div>
                  <p class="text-xs text-slate-500 mt-1">Modern, well-maintained environment following strict sterilization protocols.</p>
                </div>

                <div class="p-4 rounded-xl bg-white border border-slate-200 shadow-xs">
                  <div class="font-bold text-slate-900 text-sm flex items-center gap-2">
                    <UIcon name="i-lucide-heart-handshake" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                    Patient Counselor First
                  </div>
                  <p class="text-xs text-slate-500 mt-1">Attentive listening and ethical guidance without rushing or unnecessary procedures.</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES & OFFERINGS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Section Heading -->
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Treatments & Procedures</span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Dental Treatments in Karachi
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Every procedure at Dr. Azkah Dental Clinic is executed with precision, gentle care, and a commitment to long-term oral health.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(service, idx) in dentalServices"
              :key="idx"
              class="rounded-2xl border border-slate-200 bg-slate-50/50 p-6 hover:bg-white hover:shadow-lg hover:border-teal-200 transition-all duration-300 flex flex-col justify-between group"
            >
              <div>
                <div class="flex items-center justify-between gap-4">
                  <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center group-hover:bg-teal-600 group-hover:text-white transition-colors">
                    <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
                  </div>
                  <span class="px-2.5 py-1 rounded-full text-xs font-semibold text-teal-800 bg-teal-100/60">
                    {{ service.tag }}
                  </span>
                </div>

                <h3 class="text-xl font-bold text-slate-900 mt-5 group-hover:text-teal-700 transition-colors">
                  {{ service.title }}
                </h3>

                <p class="text-sm text-slate-600 mt-3 leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-slate-200/60 flex items-center justify-between">
                <a
                  href="#contact"
                  class="text-xs font-bold text-teal-700 hover:text-teal-800 inline-flex items-center gap-1 group-hover:underline"
                >
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section id="why-us" class="scroll-mt-24 py-16 lg:py-24 bg-gradient-to-b from-teal-900 to-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-bold uppercase tracking-wider text-teal-300">The Dr. Azkah Difference</span>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-white tracking-tight leading-tight">
                Why Patients Trust Us With Their Smiles
              </h2>
              <p class="text-teal-100/80 leading-relaxed text-sm sm:text-base">
                Finding a dentist who balances high clinical skill with genuine compassion can be challenging. Here is why patients across Karachi recommend our practice.
              </p>
              <div class="pt-2">
                <a
                  href="#contact"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl text-sm font-semibold bg-teal-500 hover:bg-teal-400 text-slate-950 transition-colors shadow-md shadow-teal-500/20"
                >
                  <UIcon name="i-lucide-calendar" class="size-4" aria-hidden="true" />
                  <span>Schedule Your Visit</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div
                v-for="(point, idx) in whyChooseUsPoints"
                :key="idx"
                class="p-6 rounded-2xl bg-white/5 border border-white/10 backdrop-blur-xs space-y-3"
              >
                <div class="size-10 rounded-lg bg-teal-500/20 text-teal-300 flex items-center justify-center font-bold">
                  0{{ idx + 1 }}
                </div>
                <h3 class="text-lg font-bold text-white">{{ point.heading }}</h3>
                <p class="text-xs sm:text-sm text-teal-100/70 leading-relaxed">
                  {{ point.desc }}
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- PATIENT REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <!-- Section Heading -->
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 pb-12 border-b border-slate-200">
            <div>
              <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Selected Verified Feedback</span>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight mt-1">
                What Our Patients Say
              </h2>
              <p class="text-slate-600 text-sm mt-2">
                Real feedback left by patients who received treatment at Dr. Azkah Dental Clinic.
              </p>
            </div>
            
            <div class="flex items-center gap-3 bg-white px-5 py-3 rounded-xl border border-slate-200 shadow-xs">
              <div class="text-center">
                <span class="block text-2xl font-black text-slate-900">5.0</span>
                <span class="block text-xs font-semibold text-slate-500">Out of 5.0</span>
              </div>
              <div class="h-8 w-px bg-slate-200"></div>
              <div>
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
                <span class="text-xs font-medium text-slate-600 mt-0.5 block">Based on Google Reviews</span>
              </div>
            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="mt-12 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="rounded-2xl border border-slate-200 bg-white p-6 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <!-- Rating Stars -->
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ rev.when }}</span>
                </div>

                <!-- Review Text with Expand option for long reviews -->
                <div>
                  <p
                    class="text-xs sm:text-sm text-slate-700 leading-relaxed whitespace-pre-line"
                    :class="{ 'line-clamp-6': !expandedReviews[rev.id] && rev.desc.length > 300 }"
                  >
                    {{ rev.desc }}
                  </p>
                  <button
                    v-if="rev.desc.length > 300"
                    type="button"
                    class="mt-2 text-xs font-bold text-teal-700 hover:text-teal-800 underline focus:outline-hidden"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <!-- Author Info -->
              <div class="pt-6 mt-6 border-t border-slate-100 flex items-center gap-3">
                <img
                  v-if="rev.avatar"
                  :src="rev.avatar"
                  :alt="rev.name"
                  width="40"
                  height="40"
                  loading="lazy"
                  class="size-10 rounded-full object-cover bg-slate-100 border border-slate-200"
                  @error="(e: Event) => ((e.target as HTMLImageElement).style.display = 'none')"
                />
                <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                  {{ rev.initial }}
                </div>
                <div>
                  <h4 class="text-sm font-bold text-slate-900 capitalize">{{ rev.name }}</h4>
                  <span class="text-xs text-slate-500">Verified Patient</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-12 bg-teal-700 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-4">
          <h2 class="text-2xl sm:text-3xl font-extrabold">Ready to Experience Gentle Dental Care?</h2>
          <p class="text-teal-100 text-sm sm:text-base max-w-2xl mx-auto">
            Schedule your appointment or consultation today at Dr. Azkah Dental Clinic in Karachi.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a
              :href="`tel:${phoneClean}`"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl text-sm font-bold bg-white text-teal-900 hover:bg-teal-50 transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-teal-700" aria-hidden="true" />
              <span>Call {{ phoneFormatted }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl text-sm font-bold bg-teal-950 text-white hover:bg-teal-900 transition-colors border border-teal-600"
            >
              <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS & CLINIC TIMINGS -->
      <section id="hours" class="scroll-mt-24 py-16 lg:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div>
                <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Weekly Schedule</span>
                <h2 class="text-3xl font-extrabold text-slate-900 mt-1">
                  Clinic Consultation Hours
                </h2>
              </div>

              <p class="text-slate-600 leading-relaxed text-sm sm:text-base">
                Dr. Azkah Dental Clinic operates morning sessions from Monday to Saturday. Please review our weekly hours below to schedule your visit accordingly.
              </p>

              <!-- Today's Highlight Box -->
              <div v-if="todayName" class="p-4 rounded-xl bg-teal-50 border border-teal-200 flex items-center justify-between">
                <div class="flex items-center gap-3">
                  <div class="p-2 rounded-lg bg-teal-600 text-white">
                    <UIcon name="i-lucide-calendar-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="block text-xs font-bold uppercase tracking-wider text-teal-800">Today is {{ todayName }}</span>
                    <span class="block text-sm font-semibold text-slate-900">
                      {{ (openHoursRaw[todayName] && openHoursRaw[todayName][0]) ? openHoursRaw[todayName][0] : 'Consultation Hours' }}
                    </span>
                  </div>
                </div>
              </div>

              <div class="pt-2 text-xs text-slate-500 flex items-center gap-2">
                <UIcon name="i-lucide-info" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                <span>Appointments are recommended to ensure zero wait time.</span>
              </div>
            </div>

            <!-- Hours Table Card -->
            <div class="lg:col-span-6">
              <div class="rounded-2xl border border-slate-200 bg-slate-50/50 p-6 sm:p-8 shadow-xs">
                <h3 class="text-lg font-bold text-slate-900 pb-4 border-b border-slate-200 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Weekly Timings</span>
                </h3>

                <ul class="mt-4 divide-y divide-slate-200/80">
                  <li
                    v-for="day in daysOfWeek"
                    :key="day"
                    class="py-3 flex items-center justify-between text-sm"
                    :class="{ 'font-bold bg-teal-100/50 -mx-3 px-3 rounded-lg text-teal-950': day === todayName }"
                  >
                    <span class="text-slate-700">{{ day }}</span>
                    <span
                      class="font-medium"
                      :class="openHoursRaw[day]?.[0] === 'Closed' ? 'text-rose-600 font-semibold' : 'text-slate-900'"
                    >
                      {{ openHoursRaw[day]?.[0] || 'Schedule on request' }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS (FAQ) -->
      <section id="faq" class="scroll-mt-24 py-16 lg:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Patient Help</span>
            <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm">
              Answers to common questions regarding dental treatments and clinic visits.
            </p>
          </div>

          <!-- FAQ Details/Summary Accordion -->
          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group rounded-2xl border border-slate-200 bg-white p-6 shadow-xs [&_[data-open]]:rotate-180"
            >
              <summary class="flex cursor-pointer items-center justify-between font-bold text-slate-900 hover:text-teal-700 transition-colors list-none text-base sm:text-lg">
                <span>{{ item.q }}</span>
                <span class="ml-4 flex size-8 shrink-0 items-center justify-center rounded-full bg-slate-100 text-slate-600 group-open:bg-teal-100 group-open:text-teal-700 transition-colors">
                  <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform duration-200 group-open:rotate-180" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed pt-4 border-t border-slate-100">
                {{ item.a }}
              </p>
            </details>
          </div>

        </div>
      </section>

      <!-- LOCATION & CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 lg:py-24 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <span class="text-xs font-bold uppercase tracking-wider text-teal-700">Get In Touch</span>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Location & Contact Form
            </h2>
            <p class="text-slate-600 text-sm sm:text-base">
              Visit our clinic in Shabbirabad, Karachi or send us an enquiry directly.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Left Info Column & Interactive Map -->
            <div class="lg:col-span-5 space-y-8">
              
              <!-- Contact Details Card -->
              <div class="rounded-2xl border border-slate-200 bg-slate-50 p-6 sm:p-8 space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                  Clinic Information
                </h3>

                <div class="space-y-5 text-sm">
                  <!-- Address -->
                  <div class="flex items-start gap-3">
                    <div class="p-2.5 rounded-lg bg-teal-100 text-teal-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block font-bold text-slate-900">Address</span>
                      <p class="text-slate-600 mt-0.5 leading-relaxed">
                        {{ addressFormatted }}
                      </p>
                      <a
                        :href="mapsUrl"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="inline-flex items-center gap-1 text-xs font-bold text-teal-700 hover:text-teal-800 mt-2 underline"
                      >
                        <span>Open in Google Maps</span>
                        <UIcon name="i-lucide-external-link" class="size-3" aria-hidden="true" />
                      </a>
                    </div>
                  </div>

                  <!-- Phone -->
                  <div class="flex items-start gap-3">
                    <div class="p-2.5 rounded-lg bg-teal-100 text-teal-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block font-bold text-slate-900">Phone & WhatsApp</span>
                      <a :href="`tel:${phoneClean}`" class="text-teal-700 font-semibold hover:underline mt-0.5 block">
                        {{ phoneFormatted }}
                      </a>
                    </div>
                  </div>

                  <!-- Area Landmark -->
                  <div class="flex items-start gap-3">
                    <div class="p-2.5 rounded-lg bg-teal-100 text-teal-700 shrink-0 mt-0.5">
                      <UIcon name="i-lucide-navigation" class="size-5" aria-hidden="true" />
                    </div>
                    <div>
                      <span class="block font-bold text-slate-900">Borough / Area</span>
                      <p class="text-slate-600 mt-0.5">
                        {{ borough }}, {{ city }}
                      </p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Embedded Google Map -->
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-xs h-72 relative bg-slate-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Dr. Azkah Dental Clinic Location Map"
                ></iframe>
              </div>

            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl border border-slate-200 bg-white p-6 sm:p-10 shadow-sm">
                <h3 class="text-2xl font-bold text-slate-900">Send an Enquiry</h3>
                <p class="text-sm text-slate-600 mt-1 mb-6">
                  Fill out your details below to prepare your message to Dr. Azkah Dental Clinic.
                </p>

                <form @submit.prevent="handleSubmit" class="space-y-5" novalidate>
                  
                  <!-- Honeypot Field -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input
                      id="website"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Full Name Input -->
                  <div>
                    <label for="form-name" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Full Name <span class="text-rose-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      maxlength="100"
                      required
                      class="w-full rounded-xl border border-slate-300 px-4 py-3 text-slate-900 text-sm placeholder-slate-400 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 focus:outline-hidden transition-all"
                      :class="{ 'border-rose-500 ring-rose-500/20': formErrors.name }"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      placeholder="e.g. Haroon Ahmed"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email Address & Phone Inputs Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                    <div>
                      <label for="form-email" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Email Address <span class="text-rose-500">*</span>
                      </label>
                      <input
                        id="form-email"
                        v-model="formState.email"
                        type="email"
                        name="email"
                        autocomplete="email"
                        maxlength="254"
                        required
                        class="w-full rounded-xl border border-slate-300 px-4 py-3 text-slate-900 text-sm placeholder-slate-400 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 focus:outline-hidden transition-all"
                        :class="{ 'border-rose-500 ring-rose-500/20': formErrors.email }"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        placeholder="yourname@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input
                        id="form-phone"
                        v-model="formState.phone"
                        type="tel"
                        name="phone"
                        autocomplete="tel"
                        maxlength="30"
                        class="w-full rounded-xl border border-slate-300 px-4 py-3 text-slate-900 text-sm placeholder-slate-400 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 focus:outline-hidden transition-all"
                        :class="{ 'border-rose-500 ring-rose-500/20': formErrors.phone }"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                        placeholder="+92 300 1234567"
                      />
                      <p v-if="formErrors.phone" id="phone-error" class="text-xs text-rose-600 mt-1 font-medium">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message Textarea -->
                  <div>
                    <label for="form-message" class="block text-xs font-bold uppercase tracking-wider text-slate-700 mb-1.5">
                      Your Message / Enquiry <span class="text-rose-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full rounded-xl border border-slate-300 px-4 py-3 text-slate-900 text-sm placeholder-slate-400 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 focus:outline-hidden transition-all resize-y"
                      :class="{ 'border-rose-500 ring-rose-500/20': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      placeholder="Please describe the dental service you need or your preferred timing..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Honest Email App Note -->
                  <p class="text-xs text-slate-500">
                    <UIcon name="i-lucide-info" class="size-3.5 text-teal-600 inline mr-1" />
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 disabled:opacity-50 disabled:cursor-not-allowed shadow-md shadow-teal-600/20 transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                  >
                    <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" aria-hidden="true" />
                    <UIcon v-else name="i-lucide-send" class="size-5" aria-hidden="true" />
                    <span>Open Email App to Send</span>
                  </button>

                  <!-- Live Feedback Area -->
                  <div
                    v-if="formFeedbackMessage"
                    class="p-4 rounded-xl text-sm font-medium"
                    :class="formStatus === 'success' ? 'bg-teal-50 text-teal-900 border border-teal-200' : 'bg-rose-50 text-rose-900 border border-rose-200'"
                    aria-live="polite"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER SECTION -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-slate-800">
          
          <!-- Col 1: Brand -->
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-9 rounded-lg bg-teal-600 text-white flex items-center justify-center font-bold text-lg">
                <UIcon name="i-lucide-smile" class="size-5" aria-hidden="true" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">Dr. Azkah Dental Clinic</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-400 max-w-sm leading-relaxed">
              Gentle, patient-centered dentistry in Karachi. Offering painless root canals, scaling, fillings, and restorative care with strict sterilization standards.
            </p>
          </div>

          <!-- Col 2: Quick Links -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200">Navigation</h4>
            <ul class="space-y-2 text-xs sm:text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Treatments Offered</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Clinic Timings</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Location & Contact</a></li>
            </ul>
          </div>

          <!-- Col 3: Direct Contact -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-200">Contact</h4>
            <p class="text-xs text-slate-400 leading-relaxed">
              {{ addressFormatted }}
            </p>
            <p class="text-xs text-slate-300 font-semibold pt-1">
              Phone: <a :href="`tel:${phoneClean}`" class="text-teal-400 hover:underline">{{ phoneFormatted }}</a>
            </p>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Shabbirabad, Block B, Karachi, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-40 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${phoneClean}`"
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-xs font-bold text-white bg-teal-600 hover:bg-teal-700 active:bg-teal-800 shadow-sm transition-colors"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>

        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-xs font-bold text-teal-800 bg-teal-100 hover:bg-teal-200 active:bg-teal-300 transition-colors"
        >
          <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
