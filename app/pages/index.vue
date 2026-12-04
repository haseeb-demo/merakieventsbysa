<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Merakieventsbysa",
  category: "Event planner",
  address: "BLOCK -D SOAN GARDEN Plaza HCPL Shop 25, Block D, Islamabad, 44000, Pakistan",
  phone: "+92 321 5059082",
  review_count: 18,
  review_rating: 5,
  reviews_per_rating: { "5": 18 },
  latitude: 33.5630199,
  longitude: 73.1493057,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLe17LYDYXt8ObX8gncWLh6j9GbRq4JRkJPUfkes9DJuWkElS6ZfH29_Egh7zhycgBLYSLt61di9aRCyVSDCK4Jf1p7exeETzl5f7H9SBLylylMNVkBLFmZ8OewIGc9HsEXkQ8xuRdhbmmqs=w1200-k-no",
  open_hours: {
    "Friday": ["Open 24 hours"],
    "Monday": ["Open 24 hours"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["12 PM–12 AM"],
    "Thursday": ["Open 24 hours"],
    "Tuesday": ["Open 24 hours"],
    "Wednesday": ["Open 24 hours"]
  },
  reviews: [
    { name: "maida saqib", rating: 5, text: "Beautiful decoration amazing service. The decor became the highlight of the event. Very friendly and cooperative staff. Highly recommended", date: "November 2026" },
    { name: "Rukhsana Hussain", rating: 5, text: "Amazing service! I’ve used them for birthday and Mehndi decor, and they arranged everything exactly as I wanted. Highly recommended! ❤️", date: "November 2026" },
    { name: "momina ahmad", rating: 5, text: "Beautiful Eid décor and such a helpful, welcoming team! Everything was stunning and thoughtfully arranged. Highly recommend them! May Allah put lots of barakah and khair in their business. ❤️", date: "November 2026" },
    { name: "Areej Asif", rating: 5, text: "best event planning team! they go above and beyond for you! Best attitude and so friendly 💕", date: "November 2026" },
    { name: "Al Badri International", rating: 5, text: "A very dynamic & full of innovation event management company , had a blast with them", date: "November 2026" }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional event planning services in Soan Gardens, Islamabad. Highly rated for stunning decor and personalized event management.`
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

const isMenuOpen = ref(false)
const accent = { '--brand': '#E11D48', '--brand-dark': '#BE123C', '--brand-soft': '#FFF1F2', '--brand-ink': '#9F1239' }
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="accent">
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <nav class="max-w-7xl mx-auto px-6 h-20 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <div class="text-xl font-bold">{{ business.title }}</div>
        <div class="hidden md:flex gap-8 items-center text-sm font-medium">
          <a href="#about" class="hover:text-(--brand-ink)">About</a>
          <a href="#reviews" class="hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand-ink)">Contact</a>
          <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2.5 rounded-full text-sm font-semibold transition-colors">Call Now</a>
        </div>
        <button class="md:hidden p-2" @click="isMenuOpen = !isMenuOpen" aria-label="Menu" aria-controls="mobile-menu" :aria-expanded="isMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden border-t border-stone-100 p-6 flex flex-col gap-4 bg-stone-50">
        <a href="#about" @click="isMenuOpen = false">About</a>
        <a href="#reviews" @click="isMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMenuOpen = false">Contact</a>
        <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) text-white py-3 rounded-lg text-center font-semibold">Call Now</a>
      </div>
    </header>

    <main id="skip">
      <section class="max-w-7xl mx-auto px-6 py-16 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-5xl md:text-6xl font-bold tracking-tight text-stone-950 mb-6">{{ business.title }}</h1>
          <p class="text-xl text-stone-600 mb-8 max-w-lg">Professional event planning services in Islamabad. We create memorable celebrations with stunning decor and seamless management.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-full font-semibold transition-colors">Call {{ business.phone }}</a>
            <a href="#contact" class="bg-stone-100 hover:bg-stone-200 text-stone-900 px-8 py-4 rounded-full font-semibold transition-colors">Get Directions</a>
          </div>
          <div class="mt-8 flex items-center gap-2 text-sm text-stone-600">
            <UIcon name="i-lucide-star" class="text-amber-400 size-5" />
            <span class="font-bold text-stone-900">{{ business.review_rating }}</span>
            <span>· {{ business.review_count }} reviews on Google</span>
          </div>
        </div>
        <img :src="business.thumbnail" alt="Event decor by Merakieventsbysa" class="rounded-2xl shadow-xl w-full aspect-[4/3] object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer">
      </section>

      <section id="about" class="max-w-7xl mx-auto px-6 py-20 border-t border-stone-100">
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Expert Event Planning</h2>
            <p class="text-lg text-stone-600 mb-6">Reviewers consistently highlight our team's creativity and attention to detail. Whether it's birthdays, Mehndi ceremonies, or festive Eid decor, we bring your vision to life with professional care.</p>
            <ul class="space-y-3">
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check" class="text-(--brand)" /> Professional Event Decor</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check" class="text-(--brand)" /> Seamless Coordination</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check" class="text-(--brand)" /> Friendly, Cooperative Team</li>
            </ul>
          </div>
          <div class="bg-(--brand-soft) p-8 rounded-2xl">
            <h3 class="font-bold text-lg mb-4 text-(--brand-ink)">Business Facts</h3>
            <div class="space-y-4">
              <div class="flex gap-4"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ business.address }}</div>
              <div class="flex gap-4"><UIcon name="i-lucide-clock" class="text-(--brand)" /> Open 24/7 (Mon–Sat)</div>
            </div>
          </div>
        </div>
      </section>

      <section id="reviews" class="max-w-7xl mx-auto px-6 py-20 border-t border-stone-100">
        <h2 class="text-3xl font-bold mb-12">Selected Reviews</h2>
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
          <div v-for="(review, i) in business.reviews" :key="i" class="border border-stone-200 p-6 rounded-2xl flex flex-col gap-4">
            <div class="flex justify-between items-center">
              <div class="flex gap-1 text-amber-400">
                <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="size-4" />
              </div>
              <span class="text-xs text-stone-400">{{ review.date }}</span>
            </div>
            <p class="text-stone-600 flex-grow whitespace-pre-line text-sm">{{ review.text }}</p>
            <div class="font-semibold text-sm">{{ review.name }}</div>
          </div>
        </div>
      </section>

      <section id="contact" class="max-w-7xl mx-auto px-6 py-20 border-t border-stone-100">
        <h2 class="text-3xl font-bold mb-12">Visit Us</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <div class="text-lg">{{ business.address }}</div>
            <a :href="`tel:${business.phone.replace(/\s+/g, '')}`" class="block text-lg font-medium text-(--brand-ink) hover:underline">{{ business.phone }}</a>
            <a :href="`https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`" target="_blank" rel="noopener noreferrer" class="inline-block bg-(--brand) text-white px-6 py-3 rounded-full font-semibold">Get Directions</a>
          </div>
          <iframe 
            :src="`https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`" 
            class="w-full h-80 rounded-2xl border-0" 
            loading="lazy" 
            title="Location of Merakieventsbysa"
            referrerpolicy="no-referrer-when-downgrade"
          ></iframe>
        </div>
      </section>
    </main>

    <footer class="bg-stone-50 border-t border-stone-200 mt-20">
      <div class="max-w-7xl mx-auto px-6 py-12 text-sm text-stone-500 text-center">
        &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
