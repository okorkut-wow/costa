<script setup>
import provider1 from '../assets/images/provider-1.webp'
import provider2 from '../assets/images/provider-2.webp'
import provider3 from '../assets/images/provider-3.webp'
import provider4 from '../assets/images/provider-4.webp'
import provider5 from '../assets/images/provider-5.webp'
import provider6 from '../assets/images/provider-6.webp'
import provider7 from '../assets/images/provider-7.webp'
import provider8 from '../assets/images/provider-8.webp'

const providers = [
  provider1, provider2, provider3, provider4,
  provider5, provider6, provider7, provider8,
]
</script>

<template>
  <section class="max-w-[1150px] mx-auto px-6 mt-12">
    <div class="flex items-center justify-between mb-4">
      <h2 class="font-heading text-[40px] leading-[1.2] text-costa-blue-700">
        SELECTED PROVIDERS
      </h2>
      <div class="flex gap-2">
        <button
          class="w-9 h-9 bg-costa-orange-600 border-2 border-costa-amber-500 rounded-full shadow-[0px_2px_0px_0px_#c2410c] flex items-center justify-center hover:brightness-110 transition cursor-pointer"
          aria-label="Previous"
        >
          <svg class="w-4 h-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button
          class="w-9 h-9 bg-costa-orange-600 border-2 border-costa-amber-500 rounded-full shadow-[0px_2px_0px_0px_#c2410c] flex items-center justify-center hover:brightness-110 transition cursor-pointer"
          aria-label="Next"
        >
          <svg class="w-4 h-4 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="3">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </button>
      </div>
    </div>

    <div class="grid grid-cols-8 gap-2">
      <div
        v-for="(provider, i) in providers"
        :key="i"
        class="bg-white/60 backdrop-blur-md border border-white rounded-3xl overflow-hidden flex items-center justify-center p-6 aspect-[112/72]"
      >
        <img :src="provider" alt="Provider logo" class="max-h-[40px] w-auto object-contain" loading="lazy" />
      </div>
    </div>
  </section>
</template>
