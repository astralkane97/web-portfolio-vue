<template>
  <!-- data-bs-theme="dark" makes Bootstrap's inputs and select arrow suit the dark page -->
  <form class="contact-form" data-bs-theme="dark" novalidate @submit.prevent="submitForm">
    <h3 class="contact-form-title">Send me a message</h3>
    <p class="contact-form-note">Hiring, a freelance project, or a collaboration? Tell me a bit about it and I'll reply by email.</p>

    <div class="row g-3">
      <div class="col-md-6">
        <label class="form-label" for="cf-name">Name</label>
        <input v-model.trim="form.name" class="form-control" :class="{ 'is-invalid': errors.name }" id="cf-name" name="name" type="text" autocomplete="name" required>
        <div class="invalid-feedback">{{ errors.name }}</div>
      </div>
      <div class="col-md-6">
        <label class="form-label" for="cf-email">Email</label>
        <input v-model.trim="form.email" class="form-control" :class="{ 'is-invalid': errors.email }" id="cf-email" name="email" type="email" autocomplete="email" required>
        <div class="invalid-feedback">{{ errors.email }}</div>
      </div>
      <div class="col-md-6">
        <label class="form-label" for="cf-company">Company <span class="optional">(optional)</span></label>
        <input v-model.trim="form.company" class="form-control" id="cf-company" name="company" type="text" autocomplete="organization">
      </div>
      <div class="col-md-6">
        <label class="form-label" for="cf-type">I'm reaching out about</label>
        <select v-model="form.inquiry" class="form-select" id="cf-type" name="inquiry">
          <option v-for="option in inquiryOptions" :key="option">{{ option }}</option>
        </select>
      </div>
      <div class="col-12">
        <label class="form-label" for="cf-message">Message</label>
        <textarea v-model.trim="form.message" class="form-control" :class="{ 'is-invalid': errors.message }" id="cf-message" name="message" rows="5" required></textarea>
        <div class="invalid-feedback">{{ errors.message }}</div>
      </div>

      <!-- Honeypot: hidden from people, filled in by spam bots, so Formspree drops those -->
      <input v-model="form._gotcha" type="text" name="_gotcha" class="d-none" tabindex="-1" autocomplete="off">

      <div class="col-12 d-flex flex-wrap align-items-center gap-3">
        <button class="btn btn-primary" type="submit" :disabled="status === 'sending'">
          {{ status === 'sending' ? 'Sending…' : 'Send message' }}
        </button>
        <p v-if="status === 'sent'" class="form-status form-status-ok" role="status">
          Thanks, your message is on its way. I'll get back to you soon.
        </p>
        <p v-else-if="status === 'error'" class="form-status form-status-error" role="alert">
          {{ errorMessage }}
        </p>
      </div>
    </div>
  </form>
</template>

<script setup>
import { reactive, ref } from 'vue';

// Your Formspree form ID goes in a .env file: VITE_FORMSPREE_ID=abcdwxyz
// Until it's set, the form opens the visitor's email app instead.
const FORMSPREE_ID = import.meta.env.VITE_FORMSPREE_ID;
const MY_EMAIL = 'mikkobayla@gmail.com';

const inquiryOptions = ['Job opportunity', 'Freelance project', 'Collaboration', 'Something else'];

function emptyForm() {
  return { name: '', email: '', company: '', inquiry: inquiryOptions[0], message: '', _gotcha: '' };
}

const form = reactive(emptyForm());
const errors = reactive({ name: '', email: '', message: '' });
const status = ref('idle'); // idle | sending | sent | error
const errorMessage = ref('');

function validate() {
  errors.name = form.name ? '' : 'Please enter your name.';
  errors.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? '' : 'Please enter a valid email address.';
  errors.message = form.message.length >= 10 ? '' : 'Please write a short message (at least 10 characters).';
  return !errors.name && !errors.email && !errors.message;
}

async function submitForm() {
  status.value = 'idle';
  if (!validate()) return;

  // No Formspree ID yet: fall back to a pre-filled email
  if (!FORMSPREE_ID) {
    const subject = `${form.inquiry} from ${form.name}${form.company ? ` (${form.company})` : ''}`;
    const body = `${form.message}\n\n${form.name}\n${form.email}`;
    window.location.href = `mailto:${MY_EMAIL}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    return;
  }

  status.value = 'sending';
  const data = new FormData();
  data.append('name', form.name);
  data.append('email', form.email);
  data.append('company', form.company);
  data.append('inquiry', form.inquiry);
  data.append('message', form.message);
  data.append('_subject', `Portfolio: ${form.inquiry} from ${form.name}`);
  data.append('_gotcha', form._gotcha);

  try {
    const response = await fetch(`https://formspree.io/f/${FORMSPREE_ID}`, {
      method: 'POST',
      body: data,
      headers: { Accept: 'application/json' },
    });

    if (response.ok) {
      status.value = 'sent';
      Object.assign(form, emptyForm());
    } else {
      const result = await response.json().catch(() => ({}));
      errorMessage.value = result.errors?.map((e) => e.message).join(' ')
        || `Something went wrong. Please email me at ${MY_EMAIL} instead.`;
      status.value = 'error';
    }
  } catch {
    errorMessage.value = `Couldn't send right now. Please check your connection or email me at ${MY_EMAIL}.`;
    status.value = 'error';
  }
}
</script>