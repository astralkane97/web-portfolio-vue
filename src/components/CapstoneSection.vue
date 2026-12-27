<template>
  <!-- Shows the project marked "featured": true in projects.json -->
  <section v-if="capstone" id="capstone" class="section container">
    <h2 class="section-title">Capstone project</h2>

    <div class="row gy-4 gx-lg-5 align-items-start mt-3">
      <div class="col-lg-5 capstone-body">
        <span class="capstone-status">{{ capstone.status }}</span>
        <h3 class="capstone-name">{{ capstone.title }}</h3>
        <p>{{ capstone.description }}</p>
        <ul class="capstone-points">
          <li v-for="point in capstone.points" :key="point">{{ point }}</li>
        </ul>
        <ul class="tags">
          <li v-for="tag in capstone.tags" :key="tag">{{ tag }}</li>
        </ul>
        <div v-if="capstone.codeUrl || capstone.liveUrl" class="project-links">
          <a v-if="capstone.codeUrl" class="text-link" :href="capstone.codeUrl" target="_blank" rel="noopener noreferrer">View code</a>
          <a v-if="capstone.liveUrl" class="text-link" :href="capstone.liveUrl" target="_blank" rel="noopener noreferrer">Visit site</a>
        </div>
      </div>

      <!-- order-first: screenshot shows above the text on smaller screens -->
      <div class="col-lg-7 capstone-media order-first order-lg-last">
        <img v-if="capstone.image" :src="capstone.image" :alt="capstone.alt" width="900" height="600">
        <div v-else class="media-placeholder media-placeholder-wide" aria-hidden="true">
          <span>{{ capstone.title }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import projects from '../data/projects.json';

const capstone = projects.find((project) => project.featured);
</script>
