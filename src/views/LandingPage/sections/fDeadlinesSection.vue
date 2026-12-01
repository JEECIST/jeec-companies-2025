<template>
  <section>
    <sectionDivider class="section-divider"></sectionDivider>
    <h2 id="deadlines">{{ $t("deadlines.title") }}</h2>
    <div class="deadline">
      <h3>{{ $t("deadlines.first.text") }}</h3>
      <p>{{ $t("deadlines.first.date") }}</p>
    </div>
    <div class="deadline">
      <h3>{{ $t("deadlines.second.text") }}</h3>
      <p>{{ $t("deadlines.second.date") }}</p>
    </div>
    <div class="deadline">
      <h3>{{ $t("deadlines.third.text") }}</h3>
      <p>{{ $t("deadlines.third.date") }}</p>
    </div>
  </section>
</template>

<script setup>
import sectionDivider from '../components/sectionDivider.vue';
</script>

<style scoped>
section {
  position: relative;
  background-color: var(--c-acc-medium-bright-purple);
  color: var(--c-ft-light);
  text-align: center;
  padding: 3rem 5ch 10rem 5ch;
}

.section-divider {
  height: 100px;
  --color: var(--c-acc-medium-bright-purple);
}

.deadline h3 {
  padding-top: 3rem;
  font-size: clamp(1.1rem, 4vw, 1.5rem);
  font-weight: 800;
}

.deadline p {
  padding-top: 1rem;
  font-size: clamp(1.5rem, 6vw, 3.5rem);
  font-weight: 900;
}

@media screen and (max-width: 900px) {
  .section-divider {
    height: 60px;
  }
}

@media screen and (max-width: 600px) {
  .section-divider {
    height: 40px;
  }

  section {
    padding: 2rem 3ch 6rem 3ch;
  }

  section h2 {
    font-size: 1.6rem;
  }

  .deadline h3 {
    padding-top: 2rem;
  }
}
</style>