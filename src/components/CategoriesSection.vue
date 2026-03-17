<script setup>
import catTopGames from '../assets/images/cat-top-games.webp'
import catLiveGames from '../assets/images/cat-live-games.webp'
import catJackpot from '../assets/images/cat-jackpot.webp'
import catTableGames from '../assets/images/cat-table-games.webp'
import catSlotGames from '../assets/images/cat-slot-games.webp'
import catScratchBingo from '../assets/images/cat-scratch-bingo.webp'

const categories = [
  { img: catTopGames, title: ['TOP', 'GAMES'] },
  { img: catLiveGames, title: ['LIVE', 'GAMES'] },
  { img: catJackpot, title: ['JACKPOT'] },
  { img: catTableGames, title: ['TABLE', 'GAMES'] },
  { img: catSlotGames, title: ['SLOT', 'GAMES'] },
  { img: catScratchBingo, title: ['SCRATCH', '& BINGO'] },
]
</script>

<template>
  <section class="max-w-[1150px] mx-auto px-6 mt-16">
    <div class="flex flex-col items-center gap-3 mb-10 text-center">
      <h2 class="font-heading text-[48px] leading-none text-costa-blue-700">
        NO PURCHASE NECESSARY
      </h2>
      <p class="text-black font-medium text-lg">
        Sign up and enjoy with all your favorite games in one place!
      </p>
    </div>

    <div class="grid grid-cols-3 gap-4">
      <div
        v-for="category in categories"
        :key="category.title.join(' ')"
        class="flex items-center justify-between bg-white/60 backdrop-blur-md border border-white rounded-3xl overflow-hidden p-6 h-[168px]"
      >
        <div class="flex flex-col">
          <span
            v-for="(line, i) in category.title"
            :key="i"
            class="font-heading text-[32px] leading-[1.2] text-costa-blue-700"
          >
            {{ line }}
          </span>
        </div>
        <img :src="category.img" :alt="category.title.join(' ')" class="w-[120px] h-[120px] object-cover shrink-0" loading="lazy" />
      </div>
    </div>
  </section>
</template>
