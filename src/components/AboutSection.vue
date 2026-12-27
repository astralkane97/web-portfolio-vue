<template>
  <section id="about" class="section container">
    <h2 class="section-title">About me</h2>
    <div class="row gy-4 gx-lg-5 mt-3">
      <div class="col-lg-7 about-text">
        <p>
          I've spent more than seven years in operations, handling customer service,
          supplier relations, shipping logistics, and business development, most of
          it working remotely for a US company from the Philippines.
        </p>
        <p>
          That work taught me that most everyday problems are process problems, and
          that the right tool can save a team hours every week. Through Zuitt's
          full-stack bootcamp I've gone from static HTML and CSS pages to REST APIs
          with Express and MongoDB, and Vue apps that run on them.
        </p>
        <p>
          I care about pages that are clear, fast, and easy to use on any screen.
        </p>
      </div>

      <div class="col-lg-5">
        <dl class="about-facts">
          <div v-for="fact in facts" :key="fact.label">
            <dt>{{ fact.label }}</dt>
            <dd v-for="item in fact.items" :key="item">{{ item }}</dd>
          </div>
        </dl>
      </div>
    </div>
  </section>
</template>

<script setup>
const facts = [
  { label: 'Experience', items: ['7+ years in operations: customer service, supplier relations, shipping logistics, and business development'] },
  {
    label: 'Education',
    items: [
      'Master in Public Affairs, major in Strategic Planning and Public Policy',
      'BS Business Administration, major in Human Resource Development Management',
    ],
  },
  { label: 'Currently', items: ['Full-stack web development bootcamp at Zuitt, graduating January 2027'] },
  { label: 'Stack', items: ['Vue 3, Pinia, and Bootstrap on the front end; Node.js, Express.js, and MongoDB on the back end'] },
  { label: 'Based in', items: ['Philippines, working remotely'] },
];
</script>
