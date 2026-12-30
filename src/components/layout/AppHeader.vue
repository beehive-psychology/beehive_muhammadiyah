<script setup>
import { useScrollSpy } from '../../composables/useScrollSpy.js'

const links = [['#awal', 'Ringkasan'], ['#kognitif', 'Kognitif'], ['#analisis', 'Analisis'], ['#minat', 'Minat'], ['#sdq', 'SDQ'], ['#aksi', 'Tindak lanjut'], ['#catatan', 'Catatan']]
const { active, progress } = useScrollSpy(links.map(l => l[0]))
const print = () => window.print()
const base = import.meta.env.BASE_URL
</script>

<template>
<header class="st" style="--i:0"><div class="wrap flex"><strong><img class="logo" :src="base + 'logo-beehive.png'" alt="Beehive"></strong><nav><a v-for="[hash, label] in links" :key="hash" :href="hash" :class="{ active: active === hash }">{{ label }}</a></nav><div class="entry"><a href="demo.html">Dashboard demo</a><button @click="print">Cetak PDF ↗</button></div></div><div id="progress" :style="{ width: progress }"></div></header>
</template>
