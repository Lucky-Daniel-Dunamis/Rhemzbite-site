<script setup>
import Home from "./components/Home.vue";
import NavBar from "./components/NavBar.vue";

</script>

<template>
 <NavBar />
  <Home />
</template>

<style>
:root {
  --brown: #3a1919;
}
</style>

<style scoped>
* {
  color: #fff;
  padding: 0;
  margin: 0;
  box-sizing: border-box;
  list-style: none;
  text-decoration: none;
  font-family: "Poppins", sans-serif;
}

html {
  scroll-behavior: smooth;
}

html,
body {
  width: 100%;
  max-width: 100%;
}

body {
  overflow-x: hidden;
  background-color: var(--brown);
}
</style>
