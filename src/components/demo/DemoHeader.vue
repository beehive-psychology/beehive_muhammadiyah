<script setup>
import { useDemoStore } from '../../stores/demo.js'

const demo = useDemoStore()
const base = import.meta.env.BASE_URL
</script>

<template>
  <header><div class="wrap line"><a class="brand" href="index.html"><div><img class="logo on-light" :src="base + 'logo-beehive.png'" alt="Beehive"><img class="logo on-dark" :src="base + 'logo-beehive-dark.png'" alt="Beehive"><small>Institution Admin by Nala</small></div></a><div class="school">Demo CFIT<small>Demo Muhammadiyah</small></div><div class="grow"></div><small id="account">{{ demo.loggedIn ? 'Guru demo' : '' }}</small><div class="group" role="group" aria-label="Tema"><button aria-label="Mode terang" title="Mode terang" :aria-pressed="String(demo.dark === false)" @click="demo.setTheme(false)"><svg class="i" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg></button><button aria-label="Mode gelap" title="Mode gelap" :aria-pressed="String(demo.dark === true)" @click="demo.setTheme(true)"><svg class="i" viewBox="0 0 24 24"><path d="M20 14.5A8 8 0 0 1 9.5 4 8 8 0 1 0 20 14.5Z"/></svg></button></div><button id="exit" aria-label="Keluar" title="Keluar" :hidden="!demo.loggedIn" @click="demo.logout()"><svg class="i" viewBox="0 0 24 24"><path d="M3 21h11M5 21V4.5A1.5 1.5 0 0 1 6.5 3h6A1.5 1.5 0 0 1 14 4.5V21"/><path d="M11 12h.01" stroke-width="2.6"/><path d="M17 8.5l3.5 3.5-3.5 3.5M20.5 12H16.5"/></svg></button></div></header>
</template>
