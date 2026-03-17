<script setup>
import heroBg from '../assets/images/hero-bg.webp'
import logo from '../assets/images/costa-logo.webp'
import signBg from '../assets/images/sign-bg.webp'
import charRay from '../assets/images/char-ray.webp'
import charSummer from '../assets/images/char-summer.webp'
import charSunny from '../assets/images/char-sunny.webp'
import waveDivider from '../assets/images/wave-divider.webp'
</script>

<template>
  <section class="relative w-full">
    <!-- Hero background -->
    <div class="relative h-[640px] w-full overflow-hidden">
      <img
        :src="heroBg"
        alt=""
        class="absolute inset-0 w-full h-full object-cover"
        loading="eager"
      />

      <!-- Content overlay -->
      <div class="relative z-10 flex flex-col items-center pt-10 h-full">
        <!-- Logo -->
        <img :src="logo" alt="Costa Casino" class="w-[240px] h-auto" />

        <!-- Headline + CTA -->
        <div class="flex flex-col items-center gap-6 mt-10 relative">
          <div class="absolute inset-0 bg-white/60 blur-3xl rounded-full pointer-events-none" />
          <h1
            class="font-heading text-[64px] leading-none text-costa-blue-700 text-center relative"
          >
            DIVE INTO THE ACTION
          </h1>
          <button
            class="relative w-[200px] px-4 py-3 bg-costa-orange-600 border-3 border-costa-amber-500 rounded-full text-white font-bold text-base shadow-[0px_2px_16px_4px_rgba(194,65,12,0.4),0px_2px_0px_0px_#c2410c] hover:brightness-110 transition cursor-pointer"
          >
            Register now
          </button>
          <p class="relative text-black font-medium text-base">No purchase necessary</p>
        </div>
      </div>

      <!-- Log In button (top right with sign post) -->
      <div class="absolute top-0 right-[calc(50%-515px)] z-20">
        <img :src="signBg" alt="" class="w-[203px] h-[169px] object-cover" />
        <button
          class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-[70%] w-[140px] px-4 py-3 bg-costa-blue-600 border-3 border-costa-sky-400 rounded-full text-white font-bold text-base shadow-[0px_2px_16px_4px_rgba(37,99,235,0.4),0px_2px_0px_0px_#1d4ed8] hover:brightness-110 transition cursor-pointer"
        >
          Log in
        </button>
      </div>

      <!-- Characters -->
      <div class="absolute bottom-0 left-[100px] w-[500px] h-[500px] z-10 pointer-events-none">
        <img :src="charRay" alt="" class="absolute inset-0 w-full h-full object-cover" loading="eager" />
      </div>
      <div class="absolute bottom-0 right-[100px] w-[460px] h-[460px] z-10 pointer-events-none">
        <img :src="charSummer" alt="" class="absolute inset-0 w-full h-full object-cover" loading="eager" />
      </div>
      <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-[250px] h-[303px] z-20 pointer-events-none">
        <img :src="charSunny" alt="" class="w-full h-full object-contain" loading="eager" />
      </div>
    </div>

    <!-- Wave divider -->
    <img :src="waveDivider" alt="" class="w-full -mt-12 relative z-30" />
  </section>
</template>
