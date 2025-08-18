<template lang="">
  <div class="under">
    <div class="reg-img">
      <!-- <img src="img/Photoroom-20250113_205910.png" alt="Hello world"> -->
    </div>
    <div class="reg">
      <h2>Learn the Art of Baking with Me</h2>
      <p>
        Baking is a magical blend of science, art, and passion, and I am here to
        guide you through every step. My lessons are designed to make baking
        approachable, fun, and tailored to your needs. Step-by-Step Guidance I
        break down even the most complex recipes into simple, manageable steps.
        You all learn the role of each ingredient, proper measurements, and how
        to master baking temperatures, ensuring your confidence grows with every
        bake. Hands-On Learning My teaching is interactive and practical.
        Together, we all knead dough, whip batter, and decorate cakes. Baking
        with me is not just about following recipes—it is about creating lasting
        memories. Personalized and Creative Whether you are a beginner or
        looking to refine advanced skills, my lessons are flexible and
        customized for you. We all explore essential techniques, troubleshoot
        common issues, and unlock your creativity to create unique bakes. A Fun
        and Supportive Space Baking should be enjoyable! I create a relaxed and
        encouraging environment where you can experiment, learn from mistakes,
        and celebrate your progress. Are you ready to turn simple ingredients
        into extraordinary bakes? Let us start this delicious journey together!
      </p>
      <div class="un">
        <router-link to="/register" class="underbtn"> Register </router-link>
      </div>
    </div>
  </div>
</template>
<script>
export default {
  name: "Under",
};
</script>
<style scoped>
.under h2 {
  text-align: center;
  margin-bottom: 10px;
  line-height: 50px;
}

.under {
  padding: 20px;
  margin-top: 20px;
  margin-bottom: 20px;
  border: 4px solid #973416;
  border-radius: 5px;
  font-family: "Raleway";
  font-size: 20px;
  display: flex;
}

.under .reg p {
  text-align: justify;
}

@media (max-width: 1100px) {
  .reg-img {
    display: none;
  }
}

.reg {
  margin-top: 100px;
}

.reg p {
  margin-bottom: 40px;
}

.un {
  text-align: center;
  justify-content: center;
  background-color: transparent;
}

.under button {
  padding: 15px 30px;
  margin: 10px;
  background: linear-gradient(129deg, #ac492e, #3a1919);
  border-radius: 20px;
  font-size: 16px;
  color: #fff;
  border: none;
}
</style>
