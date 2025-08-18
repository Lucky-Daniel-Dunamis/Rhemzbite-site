<!-- components/Home.vue -->
<template>
 <MainBanner id="banner" />
  <AboutUs id="about" />
  <OurProduct id="products" />
  <Count :targetCount="230456" />
  <TestimonialSection id="testimonials" />
  <Under id="under" />
  <Contact id="contact" />
</template>

<script setup>
import MainBanner from "./MainBanner.vue";
import AboutUs from "./AboutUs.vue";
import OurProduct from "./OurProduct.vue";
import Count from "./Count.vue";
import TestimonialSection from "./Testimonial.vue";
import Under from "./Under.vue";
import Contact from "./Contact.vue";
</script>
