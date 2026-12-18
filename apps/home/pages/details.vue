<template>
  <div>
    <NuxtLayout>
      <DataViewDetails v-if="product" :product="product" :src="src" />
    </NuxtLayout>
  </div>
</template>

<script lang="ts" setup>
definePageMeta({
  layout: 'details',
  middleware(to, from) {
    // Capture the route that brought us here (SPA-safe)
    if (from.name && from.fullPath !== to.fullPath) {
      useState<string | null>('detailsReferrer', () => null).value = from.fullPath
    }
  },
})

const route = useRoute()
const src = route.query.src

if (typeof src !== 'string') {
  throw createError({ statusCode: 404, statusMessage: 'Seite nicht gefunden', fatal: true })
}

const mainMenu = useMainMenu()
const { data: navigation } = await useAsyncData('navigation', () => fetchContentNavigation())
const { data: product } = await useAsyncData('home', () => queryContent(src).findOne())

// A renamed or removed file must not crash the stepper (it answered HTTP 500, streamline S18).
// Old course links (newsletters, bookmarks) go to the current Einstiege offer; anything else is a 404.
if (!product.value) {
  if (src.startsWith('/agenda/einstiege-ins-theaterspiel-')) {
    await navigateTo('/ausbildung-theaterpaedagogik/kurs_einstiege_ins_theaterspiel', { redirectCode: 302 })
  } else {
    throw createError({ statusCode: 404, statusMessage: 'Seite nicht gefunden', fatal: true })
  }
}

mainMenu.value.navigation = navigation.value ?? []

if (typeof product.value?.navigation_highlight === 'string') {
  refreshMainMenu(product.value.navigation_highlight)
}
</script>
