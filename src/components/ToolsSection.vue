<template>
  <section id="tools" class="section container">
    <h2 class="section-title">Tools I use</h2>
    <p class="section-intro">The languages, frameworks, and tools I've used across the bootcamp, from front end and back end to hosting and project management.</p>

    <!-- Bootstrap grid: 2 per row on phones, 3 on tablets, 5 on desktop -->
    <ul class="tools-grid row row-cols-2 row-cols-md-3 row-cols-lg-5 g-3">
      <li v-for="tool in tools" :key="tool.id" class="col">
        <div class="tool">
          <!-- v-html because the icon markup is stored in tools.json -->
          <svg class="tool-icon" viewBox="0 0 48 48" aria-hidden="true" v-html="tool.icon"></svg>
          <h3>{{ tool.name }}</h3>
          <p>{{ tool.description }}</p>
        </div>
      </li>
    </ul>
  </section>
</template>

<script setup>
import tools from '../data/tools.json';
</script>
