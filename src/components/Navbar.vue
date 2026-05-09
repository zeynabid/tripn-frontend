<script setup lang="ts">
const navItems = [
  { name: 'Start', link: '#' },
  { name: 'Reisen', link: '#' },
  { name: 'Planer', link: '#' },
  { name: 'Kontakt', link: '#' }
]
</script>

<template>
  <nav class="navbar">
    <div class="logo">Tripn</div>

    <ul class="nav-links">
      <li v-for="item in navItems" :key="item.name">
        <a :href="item.link">
          {{ item.name }}
        </a>
      </li>
    </ul>
  </nav>
</template>

<style scoped>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 32px;
  background-color: #1f2937;
  color: white;
}

.logo {
  font-size: 22px;
  font-weight: bold;
}

.nav-links {
  display: flex;
  gap: 24px;
  list-style: none;
}

.nav-links a {
  color: white;
  text-decoration: none;
}

.nav-links a:hover {
  text-decoration: underline;
}
</style>
