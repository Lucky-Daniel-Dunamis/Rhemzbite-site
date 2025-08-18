<template lang="">
  <div class="container">
    <form class="form">
      <h2>Registration Form</h2>

      <label for="fullname">Full Name</label>
      <input type="text" id="fullname" placeholder="Enter full name" />

      <label for="email">Email Address</label>
      <input type="email" id="email" placeholder="Enter email address" />

      <div class="row">
        <div class="column">
          <label for="mobile">Mobile Number</label>
          <input type="tel" id="mobile" placeholder="Enter mobile number" />
        </div>
        <div class="column">
          <label for="birthdate">Birth Date</label>
          <input type="date" id="birthdate" />
        </div>
      </div>

      <label>Gender</label>
      <div class="gender">
        <label><input type="radio" name="gender" /> Male</label>
        <label><input type="radio" name="gender" /> Female</label>
      </div>

      <label for="address">Address</label>
      <input type="text" id="address" placeholder="Enter address" />

      <div class="row">
        <div class="column">
          <label for="country">Country</label>
          <select id="country">
            <option>Select</option>
            <option>Nigeria</option>
            <option>Ghana</option>
            <option>Kenya</option>
          </select>
        </div>
        <div class="column">
          <label for="postal">Postal Code</label>
          <input type="text" id="postal" placeholder="Enter postal code" />
        </div>
      </div>

      <button type="submit">Submit</button>
    </form>
    <router-link to="/Under"
      ><a href="index.html" class="home-link">← Contact</a></router-link
    >
  </div>
</template>
<script>
export default {
  name: "Register",
};
</script>
<style scoped>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #973416;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100vh;
  color: #fff;
}

.container {
  background: #3a1919;
  padding: 30px;
  border-radius: 10px;
  width: 400px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}

.form h2 {
  text-align: center;
  margin-bottom: 20px;
}

label {
  display: block;
  margin-top: 15px;
  margin-bottom: 5px;
  font-weight: bold;
}

input[type="text"],
input[type="email"],
input[type="tel"],
input[type="date"],
select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

.gender {
  display: flex;
  gap: 10px;
  margin-top: 5px;
}

.gender label {
  font-weight: normal;
}

.row {
  display: flex;
  gap: 10px;
}

.column {
  flex: 1;
}

button {
  margin-top: 20px;
  width: 100%;
  padding: 10px;
  background-color: orangered;
  border: none;
  border-radius: 5px;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background-color: rgb(172, 62, 22);
}

.home-link {
  color: #fff;
}
</style>
