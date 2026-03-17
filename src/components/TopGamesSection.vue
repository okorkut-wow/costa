<script setup>
import gameThumb1 from '../assets/images/game-thumb-1.webp'
import gameThumb2 from '../assets/images/game-thumb-2.webp'
import gameThumb3 from '../assets/images/game-thumb-3.webp'
import gameThumb4 from '../assets/images/game-thumb-4.webp'
import gameThumb5 from '../assets/images/game-thumb-5.webp'
import gameThumb6 from '../assets/images/game-thumb-6.webp'

const games = [
  { img: gameThumb1, tag: 'Hold & Win' },
  { img: gameThumb2, tag: 'Popular' },
  { img: gameThumb3, tag: 'Hot' },
  { img: gameThumb4, tag: 'Classic Vibes' },
  { img: gameThumb5, tag: 'Low Spins' },
  { img: gameThumb6, tag: 'Megaways' },
]
</script>

<template>
  <section class="max-w-[1150px] mx-auto px-6 mt-12">
    <div class="bg-costa-blue-700 rounded-3xl p-10 flex flex-col items-center gap-6">
      <h2 class="font-heading text-[32px] leading-[1.2] text-neutral-50 text-center">
        TOP GAMES
      </h2>

      <div class="grid grid-cols-6 gap-4 w-full">
        <div
          v-for="game in games"
          :key="game.tag"
          class="relative rounded-xl overflow-hidden border-4 border-costa-blue-600 aspect-[159/202]"
        >
          <img
            :src="game.img"
            :alt="game.tag"
            class="absolute inset-0 w-full h-full object-cover"
            loading="lazy"
          />
          <div
            class="absolute top-0 left-0 bg-costa-blue-600 px-3 py-1.5 rounded-br-lg"
          >
            <span class="text-neutral-50 text-xs font-bold">{{ game.tag }}</span>
          </div>
        </div>
      </div>

      <button
        class="w-[200px] px-4 py-3 bg-costa-orange-600 border-3 border-costa-amber-500 rounded-full text-white font-bold text-base shadow-[0px_2px_0px_0px_#c2410c] hover:brightness-110 transition cursor-pointer"
      >
        Play now
      </button>
    </div>
  </section>
</template>
