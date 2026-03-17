<script setup>
import logo from '../assets/images/costa-logo.webp'
import socialInstagram from '../assets/images/social-instagram.webp'
import socialX from '../assets/images/social-x.webp'
import socialFacebook from '../assets/images/social-facebook.webp'
import icon18plus from '../assets/images/icon-18plus.webp'
</script>

<template>
  <footer class="mt-16 bg-gradient-to-b from-costa-blue-500 to-costa-blue-800 py-16 flex flex-col items-center gap-4">
    <!-- Logo -->
    <img :src="logo" alt="Costa Casino" class="w-[160px] h-auto" />

    <!-- Links -->
    <div class="flex items-center gap-6 py-2">
      <a href="#" class="text-neutral-100 text-sm font-semibold hover:underline">Privacy Policy</a>
      <a href="#" class="text-neutral-100 text-sm font-semibold hover:underline">Responsible Gaming</a>
      <a href="#" class="text-neutral-100 text-sm font-semibold hover:underline">Terms &amp; Conditions</a>
    </div>

    <!-- 18+ notice -->
    <div class="flex items-center gap-2">
      <img :src="icon18plus" alt="18+" class="w-6 h-6" />
      <p class="text-neutral-50 text-xs">
        No accounts or game participation for those under 18.
      </p>
    </div>

    <!-- Social icons -->
    <div class="flex items-center gap-6 pb-2">
      <a href="#" aria-label="Instagram">
        <img :src="socialInstagram" alt="Instagram" class="w-10 h-10" />
      </a>
      <a href="#" aria-label="X">
        <img :src="socialX" alt="X" class="w-10 h-10" />
      </a>
      <a href="#" aria-label="Facebook">
        <img :src="socialFacebook" alt="Facebook" class="w-10 h-10" />
      </a>
    </div>

    <!-- Company info -->
    <p class="text-neutral-50 text-xs text-center max-w-[600px] leading-4">
      Costa Casino is owned and operated by MW SERVICES LIMITED incorporated and registered in Gibraltar with company number 120828 whose registered office is at 5-9 Main Street, Gibraltar GX11 1AA.
    </p>

    <!-- Copyright -->
    <p class="text-neutral-50 text-sm text-center">
      &copy; 2026 Costa Casino | All rights reserved.
    </p>
  </footer>
</template>
