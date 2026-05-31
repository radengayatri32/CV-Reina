<template>
  <div class="container">
    <img src="/foto.jpg" alt="Foto Profil" class="foto" />

    <h1>{{ nama }}</h1>
    <h3>NIM: {{ nim }}</h3>

    <h2>Riwayat Pendidikan</h2>

    <ul>
      <li v-for="(item, index) in pendidikan" :key="index">
        {{ item }}
      </li>
    </ul>
  </div>
</template>

<script setup>
const nama = "Raden Ajeng Reina Shafira Gayatri"
const nim = "245150407141004"

const pendidikan = [
  "SDK Maria Fatima",
  "SMP BSS",
  "SMK Telkom Malang"
]
</script>

<style>
.container {
  max-width: 700px;
  margin: auto;
  text-align: center;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.foto {
  width: 200px;
  border-radius: 10px;
  margin-bottom: 20px;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin: 8px 0;
}
</style>