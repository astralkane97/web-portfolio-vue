<template>
  <header class="site-header">
    <nav class="nav container" aria-label="Main">
      <a href="#landing" class="brand">Mikhael Bayla</a>
      <ul class="nav-links">
        <li v-for="link in links" :key="link.href">
          <a :href="link.href">{{ link.label }}</a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<script setup>
// One-page site: links jump to section ids
const links = [
  { label: 'About', href: '#about' },
  { label: 'Tools', href: '#tools' },
  { label: 'Projects', href: '#projects' },
  { label: 'Contact', href: '#contact' },
];
</script>
