<template>
  <article class="project">
    <div class="row align-items-center g-4 g-md-5">
      <div class="col-md-6 project-media">
        <!-- If the project has a preview link (docs or live site), the thumbnail opens it -->
        <a
          v-if="project.image && previewUrl"
          class="project-thumb"
          :href="previewUrl"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="`Open ${project.title} ${project.docsUrl ? 'documentation' : 'site'} in a new tab`"
        >
          <img :src="project.image" :alt="project.alt" width="800" height="500">
          <span class="project-thumb-label">{{ project.docsUrl ? 'View documentation' : 'Visit site' }} ↗</span>
        </a>
        <img v-else-if="project.image" :src="project.image" :alt="project.alt" width="800" height="500">
        <!-- No screenshot yet: show the project name instead -->
        <div v-else class="media-placeholder" aria-hidden="true">
          <span>{{ project.title }}</span>
        </div>
      </div>

      <div class="col-md-6 project-body">
        <p class="project-meta">{{ project.meta }}</p>
        <h3>{{ project.title }}</h3>
        <p>{{ project.description }}</p>
        <ul v-if="project.points?.length" class="project-points">
          <li v-for="point in project.points" :key="point">{{ point }}</li>
        </ul>
        <ul class="tags">
          <li v-for="tag in project.tags" :key="tag">{{ tag }}</li>
        </ul>
        <!-- Links only show when the JSON has a URL for them -->
        <div v-if="project.codeUrl || project.liveUrl || project.docsUrl" class="project-links">
          <a v-if="project.docsUrl" class="text-link" :href="project.docsUrl" target="_blank" rel="noopener noreferrer">API docs</a>
          <a v-if="project.codeUrl" class="text-link" :href="project.codeUrl" target="_blank" rel="noopener noreferrer">View code</a>
          <a v-if="project.liveUrl" class="text-link" :href="project.liveUrl" target="_blank" rel="noopener noreferrer">Visit site</a>
        </div>
      </div>
    </div>
  </article>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps({
  project: { type: Object, required: true },
});

// Docs link wins for the thumbnail; otherwise the live site
const previewUrl = computed(() => props.project.docsUrl || props.project.liveUrl);
</script>
