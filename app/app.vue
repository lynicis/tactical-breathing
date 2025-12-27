<script setup>
const siteUrl = 'https://relax.lynicis.dev'
const title = 'Tactical Breathing - Stress Relief & Box Breathing Exercise'
const description = 'A simple breathing exercise app to help reduce stress and anxiety. Practice box breathing with visual guidance. Free tactical breathing tool for focus and relaxation.'
const ogImage = `${siteUrl}/og-image.png`

useHead({
  titleTemplate: (titleChunk) => {
    return titleChunk ? `${titleChunk} - Tactical Breathing` : 'Tactical Breathing - Stress Relief & Box Breathing Exercise'
  },
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' },
    { name: 'robots', content: 'index, follow' },
    { name: 'author', content: 'Tactical Breathing' },
    { name: 'keywords', content: 'tactical breathing, box breathing, breathing exercise, stress relief, anxiety relief, meditation, relaxation, breathing technique, four-square breathing' }
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' },
    { rel: 'canonical', href: siteUrl }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  ogImage,
  ogImageAlt: 'Tactical Breathing - Box Breathing Exercise App',
  ogUrl: siteUrl,
  ogType: 'website',
  ogSiteName: 'Tactical Breathing',
  twitterCard: 'summary_large_image',
  twitterTitle: title,
  twitterDescription: description,
  twitterImage: ogImage,
  twitterImageAlt: 'Tactical Breathing - Box Breathing Exercise App'
})

useSchemaOrg([
  {
    '@type': 'WebApplication',
    'name': 'Tactical Breathing',
    description,
    'url': siteUrl,
    'applicationCategory': 'HealthApplication',
    'operatingSystem': 'Web Browser',
    'offers': {
      '@type': 'Offer',
      'price': '0',
      'priceCurrency': 'USD'
    },
    'aggregateRating': {
      '@type': 'AggregateRating',
      'ratingValue': '5',
      'ratingCount': '1'
    }
  }
])
</script>

<template>
  <UApp>
    <UMain>
      <NuxtPage />
    </UMain>
  </UApp>
</template>
