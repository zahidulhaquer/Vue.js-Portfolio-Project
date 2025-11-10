<template>
  <main class="main">
    <section id="about" class="section about">
      <h2>About Me</h2>
      <p>
        Hi! I'm a passionate Vue.js developer who loves building modern,
        responsive, and beautiful web applications.
      </p>
    </section>

    <section id="projects" class="section projects">
      <h2>Projects</h2>
      <div class="project-list">
        <div
          v-for="(project, index) in projects"
          :key="index"
          class="project-card"
        >
          <h3>{{ project.name }}</h3>
          <p>{{ project.description }}</p>
          <a :href="project.link" target="_blank">View Project</a>
        </div>
      </div>
    </section>

    <section id="contact" class="section contact">
      <h2>Contact</h2>
      <p>
        Email:
        <a href="mailto:youremail@example.com">zahidulhaquer@gmail.com</a>
      </p>
      <p>
        LinkedIn:
        <a href="https://linkedin.com" target="_blank"
          >https://www.linkedin.com/in/zahidulhaquer/</a
        >
      </p>
    </section>
  </main>
</template>

<script setup>
const projects = [
  {
    name: "Portfolio Website",
    description: "A responsive portfolio built with Vue.js and Tailwind CSS.",
    link: "#",
  },
  {
    name: "Task Tracker App",
    description: "A simple task management app using Vue 3 composition API.",
    link: "#",
  },
  {
    name: "Weather Dashboard",
    description: "A weather forecast app using OpenWeatherMap API.",
    link: "#",
  },
];
</script>

<style scoped>
.main {
  flex: 1;
  padding: 2rem;
}

.section {
  margin-bottom: 3rem;
}

.projects .project-list {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.project-card {
  background: #fff;
  border-radius: 8px;
  padding: 1.5rem;
  width: 300px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.project-card a {
  display: inline-block;
  margin-top: 0.5rem;
  color: #00bcd4;
  text-decoration: none;
}

.project-card a:hover {
  text-decoration: underline;
}
</style>
