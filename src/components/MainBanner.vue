<template>
  <div class="secmain">
    <div class="secnd">
      <h2>
        Every slice tells a story—baked with love, frosted with perfection, and
        made just for you.
      </h2>
    </div>
    <div class="frame">
      <div class="slide-images">
        <div class="img-container">
          <img src="../assets/img.1/1.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/2.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/3.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/4.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/5.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/6.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/7.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/8.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/9.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/10.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/11.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/12.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/13.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/14.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/15.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img.1/16.jpg" class="Img" alt="" />
        </div>
        <div class="img-container">
          <img src="../assets/img/17.jpg" class="Img" alt="" />
        </div>
      </div>
    </div>
    <div class="secnd2">
      <h2><i>Great taste that keeps you coming</i></h2>
    </div>
  </div>
</template>
<script>
export default {
  name: "MainBanner",
};
</script>
<style>
:root {
  --brown: #3a1919;
}
</style>
<style scoped>
* {
  background-color: var(--brown);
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
}

    .secmain {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 30px;
    /* margin-top: 200px; */
    /* margin-left: 20px;
    margin-right: 20px;
    margin-bottom: 20px; */
    height: 100vh;
}

@media screen and (max-width: 650px) {
    .secmain {
        display: block;
        text-align: center;
        margin-top: 30px;
        margin-bottom: 20px;
        height: 90vh;

    }

    .secnd {
        display: none;
    }

    .secnd2 {
        word-wrap: break-word;
        padding: 20px;
        margin-bottom: 20px;
    }

    .frame {
        height: 350px;
        width: 300px;
        /* margin: 20px; */
        margin-left: 23%;
        overflow: hidden;
        background-color: aqua;
        border-radius: 10px;
        position: absolute;
        border: 3px solid #973416;
        max-width: 300px;
    }
}

@media screen and (min-width: 650px) {

    /* .secmain {
        text-align: center;
    } */
    .secnd {
        display: block;
    }

    .secnd2 {
        display: none;
    }

}

.frame {
    height: 350px;
    width: 300px;
    text-align: center;
    overflow: hidden;
    background-color: aqua;
    border-radius: 10px;
    flex: 1;
    position: relative;
    border: 4px solid #973416;
    max-width: 300px;

}

.Img {
    width: 300px;
    height: 350px;
}

@-webkit-keyframes slide_animation {
    0% {
        left: 0px;
    }

    10% {
        left: 300px;
    }

    20% {
        left: 600px;
    }

    30% {
        left: 900px;
    }

    40% {
        left: 1200px;
    }

    50% {
        left: 1500px;
    }

    60% {
        left: 1800px;
    }

    70% {
        left: 2100px;
    }

    80% {
        left: 2400px;
    }

    90% {
        left: 2700px;
    }

    100% {
        left: 3000px;
    }
}

.slide-images {
    width: 3900px;
    height: 350px;
    margin: 0 0 0 -3000px;
    position: relative;
    -webkit-animation-name: slide_animation;
    -webkit-animation-duration: 25s;
    -webkit-animation-iteration-count: infinite;
    -webkit-animation-direction: left;
    -webkit-animation-play-state: running;
    -webkit-animation-delay: 0s;
}

.slide-images div {
    margin: 0;
    padding: 0;
    gap: 0;
}

.img-container {
    position: relative;
    float: left;
}

.secnd {
    font-size: 30px;
    width: 700px;
    margin-bottom: inherit;
    flex: 1;
    max-width: 50%;
    color: #fff;
}

</style>
