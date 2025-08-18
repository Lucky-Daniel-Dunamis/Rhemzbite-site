<template lang="">
  <div>
    <section class="contact" id="cont">
      <form
        action="https://formspree.io/f/mlddyyoj"
        class="cont-left"
        method="POST"
      >
        <div class="left-title">
          <h2>Contactn Us</h2>
          <hr />
        </div>
        <input
          type="text"
          name="name"
          placeholder="Your Name"
          class="cont-inputs"
          required
        />
        <input
          type="text"
          name="email"
          placeholder="Your Email"
          class="cont-inputs"
          required
        />
        <input
          type="file"
          name="attachment"
          placeholder="Upload image"
          accept="image/png, image/jpeg"
          class="cont-inputs"
        />
        <textarea
          name="message"
          placeholder="Your Message"
          class="cont-inputs"
          required
        ></textarea>
        <div class="link">
          <button type="submit">Submit</button>
          <div class="link2">
            <!-- <a href="https://bit.ly/RhemzBites"><i class="fa-brands fa-whatsapp"></i></a>
                    <a href="https://www.instagram.com/rhemzbites?igsh=MWhiNHF1bmU0dTVneg=="><i
                        class="fa-brands fa-square-instagram"></i></a></i>
                    <a href="http://www.tiktok.com/@rhemzbites"><i class="fa-brands fa-tiktok"></i></a> -->
          </div>
        </div>
      </form>
      <div class="cont-right">
        <!-- <img src="cont/image copy.png" alt=""> -->
      </div>
    </section>
  </div>

  <footer>
    <marquee behavior="smartSpeed" direction="">
      <p>&copy;2025:Designed by Lucans</p>
    </marquee>
  </footer>
</template>
<script>
export default {
  name: "Contact",
};
</script>
<style scoped>
.contact {
  height: 97vh;
  display: flex;
  align-items: center;
  justify-content: space-evenly;
}

.cont-left {
  display: flex;
  flex-direction: column;
  align-items: start;
  gap: 20px;
}

.left-title h2 {
  font-weight: 600;
  font-size: 40px;
  margin-bottom: 5px;
}

.left-title hr {
  border: none;
  width: 120px;
  height: 5px;
  background-color: #fff;
  margin: 20px;
}

.cont-inputs {
  width: 400px;
  height: 50px;
  border: none;
  outline: none;
  padding-left: 25px;
  font-weight: 500;
  background: #973416;
  color: #fff;
  border-radius: 50px;
}

input::placeholder {
  color: #fff;
}

.cont-left textarea {
  height: 120px;
  padding-top: 15px;
  border-radius: 20px;
}

textarea::placeholder {
  color: #fff;
}

.cont-inputs:focus {
  border: 2px solid #fff;
}

.cont-left button {
  display: inline-flex;
  align-items: center;
  padding: 15px 30px;
  font-size: 16px;
  color: #fff;
  gap: 10px;
  border: none;
  border-radius: 50px;
  background: linear-gradient(270deg, #80321a, rgb(204, 120, 120));
  cursor: pointer;
  height: 35px;
}

.cont-left button:hover {
  padding: 23px 42px;
}

.link {
  display: inline-flex;
  justify-content: space-evenly;
  gap: 50%;
}

.link2 {
  display: flex;
  justify-content: space-evenly;
}

.fa-brands {
  font-size: 25px;
  color: #973416;
  padding: 10px;
  right: 0;
}

.fa-brands:hover {
  font-size: 30px;
}

.cont-right img {
  width: 500px;
}

@media screen and (max-width: 900px) {
  .cont-right {
    display: none;
  }
}
footer {
    margin-bottom: -80px;
}
footer marquee {
  font-size: 20px;
  color: #fff;
}
</style>
