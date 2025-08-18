<template>
  <section class="test-area" id="test">
    <div class="contain">
      <div class="sec-title">
        <h2>Our Testimonial</h2>
      </div>
      <Carousel
        :items-to-show="1"
        :wrap-around="true"
        :autoplay="true"
        :autoplay-timeout="0"
        :pause-autoplay-on-hover="false"
        :transition="5000"
        class="test-content"
      >
        <Slide v-for="(testimony, index) in testimonials" :key="index">
          <div class="single-test">
            <p>{{ testimony.text }}</p>
            <div class="client-info">
              <div class="client-pic">
                <img :src="testimony.image" :alt="testimony.name" />
              </div>
              <div class="client-details">
                <h6>{{ testimony.name }}</h6>
                <span>{{ testimony.role }}</span>
              </div>
            </div>
          </div>
        </Slide>
      </Carousel>
    </div>
  </section>
</template>

<script setup>
import "vue3-carousel/dist/carousel.css";
import { Carousel, Slide } from "vue3-carousel";

const testimonials = [
  {
    text: "Rhemzbite made my day unforgettable! The cake was stunning and delicious. Every guest asked where it was from. Truly exceeded my expectations!",
    image: "test/mum.jpg",
    name: "Gold Akamiro",
    role: "A Lecturer",
  },
  {
    text: "Rhemzbite cakes are stunning and delicious! Perfect designs, rich flavors, and excellent service. They truly made my celebration special. Highly recommend for unforgettable treats!",
    image: "test/sisto.jpg",
    name: "Goodness",
    role: "A working class graduate",
  },
  {
    text: "Rhemzbite cakes are a masterpiece! Delicious flavors, beautiful designs, and exceptional service. They made my event unforgettable. Highly recommend for any occasion!",
    image: "test/fav.jpg",
    name: "Favour",
    role: "An undergraduate",
  },
  {
    text: "Rhemzbite cakes are simply amazing—perfectly baked, beautifully designed, and absolutely delicious. They made my celebration extra special. Highly recommended for all your cake needs",
    image: "test/sistk.jpg",
    name: "Blessing",
    role: "An accountant",
  },
  {
    text: "Rhemzbite cakes are a masterpiece of taste and design. Every bite is heavenly, and their service is exceptional. The perfect choice for any occasion",
    image: "test/duna.png",
    name: "Dunamis",
    role: "Web developer",
  },
  {
    text: "Rhemzbite cakes are pure magic—beautifully crafted, irresistibly delicious, and baked with love to make every occasion unforgettable!",
    image: "test/boss.jpg",
    name: "Tansi",
    role: "Senior web developer",
  },
  {
    text: "Rhemzbite delivers perfection with every cake. Stunning designs, incredible flavors, and unmatched service make every celebration truly special!",
    image: "test/sist.jpg",
    name: "Joy",
    role: "Classic looks CEO",
  },
  {
    text: "Rhemzbite delivers top-quality baked goods with rich flavors and perfect texture. Their dedication to excellence and passion for baking make every bite delightful. Highly recommended for anyone who loves fresh, homemade treats!",
    image: "test/brother.jpg",
    name: "Engr Ndubisi",
    role: "Software Engineer",
  },
];
</script>

<style scoped>
.test-area {
  width: 100%;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 50px 15px;
  /* background: #fefefe; */
}

.contain {
  max-width: 1040px;
  width: 100%;
  margin: auto;
  padding: 0 10px;
  box-sizing: border-box;
}

.sec-title {
  margin-bottom: 30px;
  text-align: center;
}

.sec-title h2 {
  font-size: 42px;
  font-weight: 800;
  color: #fff;
  margin-bottom: 10px;
  letter-spacing: 1px;
}

/* .test-content {
  padding: 0 10px;
} */

.single-test {
  border: 2px solid #973416;
  border-radius: 20px;
  padding: 30px 20px;
  /* background: #fff8f4; */
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.05);
  text-align: center;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  height: 370px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 20px;
}

.single-test:hover {
/*   transform: translateY(-5px); */
  box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
}

.single-test p {
  font-size: 16px;
  line-height: 26px;
  color: #333;
  margin: 0;
}

.client-info {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.client-pic img {
  width: 70px;
  height: 70px;
  object-fit: cover;
  border-radius: 50%;
  border: 2px solid #973416;
}

.client-details h6 {
  font-size: 18px;
  font-weight: 700;
  margin: 0;
  color: #973416;
}

.client-details span {
  font-size: 14px;
  color: #555;
}
</style>
