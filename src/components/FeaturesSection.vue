<script setup>
import iconDailyPlay from '../assets/images/icon-daily-play.webp'
import icon1000Games from '../assets/images/icon-1000-games.webp'
import iconCostaClub from '../assets/images/icon-costa-club.webp'
import iconCostaRewards from '../assets/images/icon-costa-rewards.webp'

const features = [
  { icon: iconDailyPlay, title: 'DAILY PLAY', desc: 'Fresh action,\nday after day' },
  { icon: icon1000Games, title: '1000+ GAMES', desc: 'Endless games,\nalways on deck' },
  { icon: iconCostaClub, title: 'COSTA CLUB', desc: 'Perks that\nfeel just right' },
  { icon: iconCostaRewards, title: 'COSTA REWARDS', desc: 'Rewards worth\ncoming back for' },
]
</script>

<template>
  <section class="max-w-[1150px] mx-auto px-6 -mt-6 relative z-40">
    <div class="grid grid-cols-4 gap-6">
      <div
        v-for="feature in features"
        :key="feature.title"
        class="flex flex-col items-center text-center bg-white/60 backdrop-blur-md border border-white rounded-3xl overflow-hidden pt-4 pb-6 px-4"
      >
        <img :src="feature.icon" :alt="feature.title" class="w-[120px] h-[120px] object-cover" loading="lazy" />
        <h3 class="font-heading text-[36px] leading-[1.2] text-costa-blue-700 mt-1">
          {{ feature.title }}
        </h3>
        <p class="text-black font-medium text-lg leading-7 whitespace-pre-line">
          {{ feature.desc }}
        </p>
      </div>
    </div>
  </section>
</template>
