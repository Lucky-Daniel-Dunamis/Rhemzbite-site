<template>
  <!-- <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" /> -->
    <header>
      <div class="logo">
        <img src="../assets/img/Logo.jpg" alt="" width="150px" />
      </div>
      <input type="checkbox" id="nav_check" hidden />
      <nav>
        <ul>
          <li>
            <a href="" class="active">Home</a>
          </li>
          <li>
            <a href="#about">About Us</a>
          </li>
          <li>
            <a href="#products">Our Product</a>
          </li>
          <li>
            <a href="#test">Testimonials</a>
          </li>
          <li>
            <a href="#cont">Contact Us</a>
          </li>
        </ul>
      </nav>
      <i class="fa-solid fa-cart-shopping"></i>
      <label for="nav_check" class="line">
        <div></div>
        <div></div>
        <div></div>
      </label>
    </header>
</template>
<script>

export default {
  name: "NavBar",
};
</script>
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

:root {
  --brown: #3a1919;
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
.logo img {
  width: 100px;
  border-radius: 50%;
}

header {
  position: fixed;
  z-index: 999;
  top: 0;
  left: 0;
  right: 0;
  width: 80%;
  height: auto;
  background-color: #311717;
  display: flex;
  text-align: center;
  align-items: center;
  justify-content: space-between;
  padding: 0 40px;
  border-radius: 0 0 10px 10px;
  margin: 0 auto;
}

.logo {
  width: 120px;
  margin-top: 8px;
  background-color: #311717;
}

nav {
  background-color: #311717;
}

nav ul,
nav li,
nav a {
  background-color: transparent;
  color: white;
}

nav ul {
  display: flex;
  margin: 0;
}

:deep(.cart) {
  color: #fff;
  font-size: 30px;
}
/* .cart {
  color: #fff;
  font-size: 30px;
} */

nav ul li a {
  color: #fff;
  display: block;
  margin: 0 2px;
  font-weight: 600;
  padding: 8px 18px;
  transition: 0.2s;
  border-radius: 30px;
}

nav ul li a:hover {
  background-color: #6b3232;
}

nav ul li a.active {
  background-color: #973416;
  color: #fff;
}

.line {
  display: none;
  height: fit-content;
  cursor: pointer;
  padding: 3px 8px;
  border-radius: 5px;
  transition: 0.2;
}

.line:hover {
  background-color: coral;
}

.line div {
  width: 30px;
  height: 2px;
  margin: 6px 0;
  background-color: #973416;
}

@media only screen and (max-width: 1000px) {
  header {
    width: 80%;
    padding: 0 20px;
  }

  .logo {
    margin-right: 40%;
  }

  nav {
    position: fixed;
    right: -220px;
    top: 80px;
    z-index: 999;
    width: 200px;
    height: 80vh;
    background-color: #3a1919;
    transition: 0.2s;
    box-shadow: 2px 0 20px 0 rgba(0, 0, 0, 05);
    display: flex;
    border-radius: 10px;
  }

  /* .fa-solid {
    font-size: 22px;
  } */

  nav div {
    flex: 2;
  }

  #nav_check:checked ~ nav {
    right: 0;
  }

  nav ul li a {
    margin-bottom: 5px;
    padding: 10px 15px;
    border-radius: 5px;
  }

  nav ul {
    display: block;
    padding: 0 20px;
    margin-top: 30px;
  }

  .line {
    display: block;
  }
}
</style>
