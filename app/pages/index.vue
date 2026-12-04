<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "The Royal Palm Marquee",
  category: "Wedding venue",
  address: "Plot no 4, Islamabad Expy, near Burki PSO station Kuri Road, Nawaz, Islamabad, 44000, Pakistan",
  phone: "+92 331 5886876",
  latitude: 33.646695,
  longitude: 73.1078339,
  timezone: "Asia/Karachi",
  open_hours: {
    Friday: ["12–10 PM"],
    Monday: ["12–10 PM"],
    Saturday: ["12–10 PM"],
    Sunday: ["12–10 PM"],
    Thursday: ["12–10 PM"],
    Tuesday: ["12–10 PM"],
    Wednesday: ["12–10 PM"]
  },
  reviews: [
    { name: "Khurram Shahzad", rating: 5, text: "Everything about this event reflected quality, whether it was the interior and exterior presentation, the ambiance, staff professionalism, food quality, or overall arrangements.", date: "November 2026" },
    { name: "Ahsan Nawaz Khan", rating: 5, text: "One of finest wedding halls in the capital. The decorations, furniture, cutlery, embellishments and lighting in the hall, entrance as well as the lobby were at their finest.", date: "December 2025" },
    { name: "saad abbasi", rating: 5, text: "A beautiful, newly built place with a clean and welcoming atmosphere. The spacious parking area is a big plus.", date: "August 2026" },
    { name: "Azbia Ismail", rating: 4, text: "A Week before was a Welcome party of School and it was Great to see their arrangements. Recommended", date: "October 2026" }
  ],
  attributes: [
    "Wheelchair accessible entrance",
    "Wheelchair accessible parking lot",
    "Wheelchair accessible restroom",
    "Wheelchair accessible seating"
  ]
}

const accentVars = {
  '--brand': '#0c4a6e',
  '--brand-dark': '#082f49',
  '--brand-soft': '#f0f9ff',
  '--brand-ink': '#0c4a6e'
}

const currentWeekday = ref<string | null>(null)
onMounted(() => {
  currentWeekday.value = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
})

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `The Royal Palm Marquee is a premium wedding venue in Islamabad, Nawaz. Known for quality ambiance, spacious parking, and professional service.`,
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="accentVars">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-semibold text-lg">{{ business.title }}</span>
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        <UButton :to="`tel:${business.phone.replace(/\s/g, '')}`" color="neutral" variant="solid" label="Call Now" icon="i-lucide-phone" />
      </nav>
    </header>

    <main id="skip">
      <section class="max-w-7xl mx-auto px-4 py-16 md:py-24">
        <h1 class="text-4xl md:text-6xl font-serif font-bold text-stone-950 mb-6">{{ business.title }}</h1>
        <p class="text-xl text-stone-600 max-w-2xl mb-8">Premium wedding venue in Islamabad, offering exceptional ambiance and professional event services.</p>
        <div class="flex flex-wrap gap-4">
          <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-6 py-2.5 rounded-sm font-medium transition" label="Get Directions" icon="i-lucide-map-pin" />
          <UButton :to="`tel:${business.phone.replace(/\s/g, '')}`" color="neutral" variant="outline" label="Call for Inquiries" icon="i-lucide-phone" />
        </div>
      </section>

      <section id="about" class="max-w-7xl mx-auto px-4 py-16 border-t border-stone-100">
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-serif font-bold mb-6">Experience Quality</h2>
            <p class="text-stone-600 leading-relaxed mb-6">Reviewers consistently highlight our commitment to quality, describing the ambiance and presentation as truly impressive. From interior decor to professional staff service, we ensure every detail of your special event is managed with care.</p>
            <ul class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <li v-for="attr in business.attributes" :key="attr" class="flex items-center gap-2 text-sm text-stone-700">
                <UIcon name="i-lucide-check" class="text-(--brand)" /> {{ attr }}
              </li>
            </ul>
          </div>
          <div class="bg-(--brand-soft) aspect-square rounded-sm flex items-center justify-center">
            <UIcon name="i-lucide-building-2" class="size-24 text-(--brand-ink)/20" />
          </div>
        </div>
      </section>

      <section id="reviews" class="max-w-7xl mx-auto px-4 py-16 border-t border-stone-100">
        <h2 class="text-3xl font-serif font-bold mb-10">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="rev in business.reviews" :key="rev.name" class="border border-stone-200 p-6 rounded-sm">
            <div class="flex items-center gap-1 mb-3">
              <UIcon v-for="n in 5" :key="n" name="i-lucide-star" :class="n <= rev.rating ? 'text-(--brand)' : 'text-stone-300'" class="size-4" />
            </div>
            <p class="text-stone-700 text-sm italic mb-4 line-clamp-4">"{{ rev.text }}"</p>
            <div class="text-xs font-bold text-stone-900">{{ rev.name }}</div>
            <div class="text-xs text-stone-500">{{ rev.date }}</div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-4 py-16 border-t border-stone-100">
        <h2 class="text-3xl font-serif font-bold mb-10">Visit Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div>
              <h3 class="text-sm uppercase tracking-wider font-semibold text-stone-500 mb-2">Location</h3>
              <p class="text-stone-800">{{ business.address }}</p>
            </div>
            <div>
              <h3 class="text-sm uppercase tracking-wider font-semibold text-stone-500 mb-2">Hours</h3>
              <ul class="text-sm space-y-1">
                <li v-for="(times, day) in business.open_hours" :key="day" :class="{'font-bold text-(--brand)': day === currentWeekday}">
                  {{ day }}: {{ times.join(', ') }}
                </li>
              </ul>
            </div>
            <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" color="neutral" variant="soft" label="Open in Google Maps" icon="i-lucide-external-link" />
          </div>
          <div class="aspect-video w-full rounded-sm overflow-hidden border border-stone-200">
            <iframe
              width="100%" height="100%"
              :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`"
              title="Map location of The Royal Palm Marquee"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            />
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 mt-16 py-8 text-center text-sm text-stone-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
