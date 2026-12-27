<template>
  <SiteHeader />
  <main>
    <LandingSection />
    <AboutSection />
    <ToolsSection />
    <ProjectsSection />
    <ContactSection />
  </main>
  <SiteFooter />
</template>

<script setup>
import SiteHeader from './components/SiteHeader.vue';
import LandingSection from './components/LandingSection.vue';
import AboutSection from './components/AboutSection.vue';
import ToolsSection from './components/ToolsSection.vue';
import ProjectsSection from './components/ProjectsSection.vue';
import ContactSection from './components/ContactSection.vue';
import SiteFooter from './components/SiteFooter.vue';
</script>