<template>
  <section id="projects" class="section container">
    <h2 class="section-title">Projects</h2>
    <p class="section-intro">
      My three Zuitt capstones, from a static website to a REST API and a full-stack store.
    </p>

    <!-- One ProjectCard per entry in projects.json -->
    <ProjectCard v-for="project in projects" :key="project.id" :project="project" />
  </section>
</template>

<script setup>
import ProjectCard from './ProjectCard.vue';
import projects from '../data/projects.json';
</script>
