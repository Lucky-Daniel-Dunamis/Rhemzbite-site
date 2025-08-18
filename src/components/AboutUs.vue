<template>
  <section class="about" id="about">
    <div class="about-img">
      <img src="../assets/img/Bg.png" alt="" />
    </div>
    <div class="about-text">
      <h2>About Me</h2>
      <p>
        Hi, I am Rhema, a passionate baker who loves turning simple ingredients
        into unforgettable treats. For me, baking is more than a craft—it is a
        way to share joy and create memories. From beautifully designed cakes to
        the comforting aroma of fresh bread, I am here to make every moment
        sweeter. Whether it is a wedding, birthday, or just a treat for
        yourself, I am dedicated to bringing your vision to life—one bake at a
        time!
      </p>
    </div>
  </section>
</template>
<script>
export default {
  name: "AboutUs",
};
</script>

<style>
:root {
  --brown: #3a1919;
}

*{
    background-color: var(--brown);
}

  body {
    background-color: var(--brown);
  }
</style>

<style scoped>

  .about {
    display: flex;
    text-align: center;
    align-items: center;
    margin: 20px;
    gap: 2rem;
    flex-direction: column;
    margin-bottom: 150px;
    overflow: hidden;
}

.about-img {
    margin-top: 4px;
    flex: 0 10 40%;
    background-color: transparent;
    border: 3px solid #973416;
    border-radius: 5px;
/*     box-shadow: 0 0 5px 2px #d3c1c1; */
}

.about-img img {
    width: auto;
    height: auto;
    border-radius: 50px;
    background-color: transparent;
}

.about-text {
    flex: 0 10 60%;
    color: white;
    font-family: sans-serif;
    font-size: 20px;
    /* text-align: center; */
    background-color: transparent;
    background-color: transparent;
}

.about-text h2 {
    /* text-align: center; */
    font-size: 2em;
    margin-bottom: 20px;
    color: white;
    background-color: transparent;

}

.about-text p {
    font-size: 1.1em;
    line-height: 1.3;
    text-align: justify;
    color: white;
    background-color: transparent;
}

@media (min-width: 768px) {
    .about {
        flex-direction: row;
        padding: 20px;
    }

    .about-img {
        width: 100%;
        display: row;
    }

    .about-text {
        /* width: 100%; */
    }
}
</style>
