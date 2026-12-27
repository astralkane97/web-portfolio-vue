<template>
  <section id="contact" class="section container contact">
    <h2 class="section-title">Contact</h2>

    <div class="row gy-5 gx-lg-5">
      <div class="col-lg-5">
        <p class="section-intro">
          Open to junior web development roles, freelance work, and collaboration.
          Use the form, or email me directly.
        </p>

        <a class="contact-email" href="mailto:mikkobayla@gmail.com">mikkobayla@gmail.com</a>

        <ul class="contact-links">
          <li v-for="link in links" :key="link.label">
            <a class="text-link" :href="link.url" target="_blank" rel="noopener noreferrer">{{ link.label }}</a>
          </li>
        </ul>
        <p class="contact-location">Philippines, available for remote work</p>
      </div>

      <div class="col-lg-7">
        <ContactForm />
      </div>
    </div>
  </section>
</template>

<script setup>
import ContactForm from './ContactForm.vue';

const links = [
  { label: 'GitHub', url: 'https://github.com/astralkane97' },
  // Add LinkedIn here when ready, e.g.
  // { label: 'LinkedIn', url: 'https://www.linkedin.com/in/your-profile-name' },
];
</script>