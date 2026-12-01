<template>
  <section>
    <sectionDivider class="section-divider" :flipped=true></sectionDivider>
    <img class="circuit-traces" src="/src/assets/Traces.png" alt="" aria-hidden="true">
    <h2>{{ $t("why-participate-section.title") }}</h2>
    <p>{{ $t("why-participate-section.text") }}</p>
    <div class="flex-wrapper">
      <div class="card" v-for="(text, key) in $tm('why-participate-section.cards')">
        <!-- <img :src="'/src/assets/why-participate/' + key + '.svg'" :alt="key"> -->
        <img :src="getImageUrl(key)" :alt="key">
        <p>{{ text }}</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import sectionDivider from '../components/sectionDivider.vue';

const getImageUrl = (src) => {
  return new URL(`../../../assets/why-participate/${src}.svg`, import.meta.url).href;
}
</script>

<style scoped>
section {
  background-color: var(--c-bg);
  position: relative;
  color: var(--c-ft-light);
  padding-bottom: 100px;
  text-align: center;
}

.section-divider {
  --color: var(--c-bg);
  height: 80px;
}

.content {
  background-color: inherit;
}

section>h2 {
  margin: 0 auto;
  width: fit-content;
  padding: 0 1ch;
  padding-top: 3rem;
}

section>p {
  max-width: 95ch;
  margin: 0 auto;
  padding: 0 5ch;
  padding-top: 2rem;
}

.flex-wrapper {
  padding: 4rem 2rem;
  max-width: 800px;
  margin: 0 auto;

  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2.5rem 3rem;
}

.flex-wrapper .card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1.5rem;
  padding: 2rem 1.5ch;
  border: var(--c-acc-blue) solid 2px;
  border-radius: 8px;
  background-color: color-mix(in srgb, var(--c-acc-blue) 10%, transparent);
}

.circuit-traces {
  position: absolute;
  right: 0;
  top: 5rem;
  width: 15rem;
  transform: scaleX(-1);
  pointer-events: none;
}

@media screen and (max-width: 900px) {
  .section-divider {
    height: 60px;
  }

  .flex-wrapper {
    grid-template-columns: repeat(2, 1fr);
  }

    .circuit-traces {
    width: 10rem;
    top: 1rem;
    opacity: 0.5;
    z-index: 0;
  }
}

@media screen and (max-width: 600px) {
  .section-divider {
    height: 40px;
  }

 .flex-wrapper {
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
    padding: 2rem 1.5rem;
  }

  .flex-wrapper .card {
    padding: 1.2rem 1ch;
    gap: 1rem;
  }

  .flex-wrapper .card img {
    width: 3rem;
    height: 3rem;
  }

  .flex-wrapper .card p {
    width: auto;
    font-size: 0.8rem;
    overflow-wrap: break-word;
  }

  section > h2 {
    font-size: 1.6rem;
    padding: 0 2ch;
  }
}
</style>