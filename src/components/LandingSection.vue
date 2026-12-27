<template>
  <section id="landing" class="landing container">
    <div class="row align-items-center gy-5 gx-lg-5">
      <div class="col-lg-7 landing-text">
        <p class="landing-greeting">Hi, I'm</p>
        <h1 class="landing-name">Mikhael Justine Z. Bayla</h1>
        <p class="landing-lead">
          An operations professional training as a full-stack web developer.
          I build responsive front ends with Vue and Bootstrap, and REST APIs
          with Node.js, Express, and MongoDB.
        </p>
        <div class="landing-actions">
          <a class="btn btn-primary" href="#projects">See my projects</a>
          <a class="btn btn-ghost" href="#contact">Get in touch</a>
        </div>
      </div>

      <!-- order-first: photo shows above the text on smaller screens -->
      <div class="col-lg-5 order-first order-lg-last d-flex justify-content-center justify-content-lg-end">
        <figure id="profile-picture" class="profile-picture">
          <img src="/assets/mikko.jpeg" alt="Portrait of Mikhael Justine Z. Bayla" width="440" height="550">
          <figcaption>Mikhael, based in the Philippines</figcaption>
        </figure>
      </div>
    </div>
  </section>
</template>
