<template>
  <div class="counter-wrapper">
    <div class="counter"></div>
    <h2 class="count" :data-target="targetCount">{{ displayedCount }} +</h2>
    <h1>Successful orders still counting</h1>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

const props = defineProps({
  targetCount: {
    type: Number,
    required: true,
  },
  speed: {
    type: Number,
    default: 97, // Default value as in your original code
  },
  animationDuration: {
    type: Number,
    default: 150, // Default value for setTimeout as in your original code
  }
});

const displayedCount = ref(0);

const animateCount = () => {
  const target = props.targetCount;
  const inc = target / props.speed;

  const updateCount = () => {
    if (displayedCount.value < target) {
      displayedCount.value = Math.min(target, Math.floor(inc + displayedCount.value)); // Ensure we don't exceed the target
      setTimeout(updateCount, props.animationDuration);
    } else {
      displayedCount.value = target; // Ensure it ends exactly on the target
    }
  };

  updateCount();
};

onMounted(() => {
  animateCount();
});
</script>

<style scoped>
/* Add your CSS styles here if needed.
   For example, if .counter-wrapper, .counter, .count have specific styling. */
.counter-wrapper {
  text-align: center;
  padding: 0px;
}

.count {
  font-size: 3em;
  color: #009688; 
}

h1 {
    margin: 0;
    padding: 0;
    font-size: 30px;
}
</style>