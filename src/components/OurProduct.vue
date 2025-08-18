<!-- action="https://formspree.io/f/manjoape"
  method="POST" -->
<template>
  <div class="container" id="products">
    <h2 class="heading">Our Products</h2>

    <div class="filter-buttons">
      <button
        v-for="category in categories"
        :key="category.name"
        @click="filterCategory(category.name)"
        class="filter-button"
      >
        <!-- <img
          :src="category.icon"
          alt=""
          style="
            width: 24px;
            height: 24px;
            border-radius: 50%;
            margin-right: 0.5rem;
          "
        /> -->
        {{ category.name }}
      </button>
    </div>

    <transition-group name="fade" tag="div" class="product-grid five-cols">
      <div
        v-for="(item, index) in visibleItems"
        :key="item.id"
        class="product-item"
      >
        <img
          :src="item.image"
          @click="enlargeImage(item.image)"
          class="product-image"
        />
        <div class="product-info">
          <p class="product-name">{{ item.name }}</p>
          <p class="product-price">₦{{ item.price }}</p>
          <button @click="addToCart(item, $event)" class="add-to-cart-button">
            Add to Cart
          </button>
        </div>
      </div>
    </transition-group>

    <div v-if="showSeeMore" class="see-more">
      <button @click="loadMore" class="see-more-button">See More</button>
    </div>

    <div
      v-if="enlargedImage"
      @click.self="enlargedImage = null"
      class="image-modal"
    >
      <img :src="enlargedImage" class="modal-image" />
    </div>

    <div class="cart" v-if="showCart">
      <button class="close-cart" @click="showCart = false">×</button>
      <h3 class="cart-heading">Cart</h3>
      <ul class="cart-items">
        <li v-for="item in cart" :key="item.id" class="cart-item">
          <span>{{ item.name }} (₦{{ item.price }})</span>
        </li>
      </ul>
      <div class="cart-total">Total: ₦{{ cartTotal }}</div>
      <button class="order-now" @click="openOrderModal">Order Now</button>
    </div>

    <button class="toggle-cart-button" @click="showCart = !showCart">
      🛒 ({{ cart.length }})
    </button>

    <div
      v-if="showOrderModal"
      class="order-modal-overlay"
      @click.self="closeOrderModal"
    >
      <div class="order-modal-content">
        <h3>Confirm Your Order</h3>
        <p>Please provide your details to complete the order.</p>
        <form @submit.prevent="submitOrder">
          <div class="form-group">
            <label for="clientName">Your Name:</label>
            <input type="text" id="clientName" v-model="clientName" required />
          </div>
          <div class="form-group">
            <label for="clientPhone">Phone Number:</label>
            <input type="tel" id="clientPhone" v-model="clientPhone" required />
          </div>
          <div class="form-group">
            <label for="deliveryLocation">Delivery Location:</label>
            <textarea
              id="deliveryLocation"
              v-model="deliveryLocation"
              rows="3"
              required
            ></textarea>
          </div>
          <p class="order-summary-text">
            **Your Order Summary (will be sent):**
          </p>
          <ul class="order-summary-list">
            <li v-for="item in cart" :key="item.id">
              {{ item.name }} - ₦{{ item.price }}
            </li>
          </ul>
          <p class="order-summary-total">**Total: ₦{{ cartTotal }}**</p>
          <div class="modal-actions">
            <button
              type="button"
              @click="closeOrderModal"
              class="cancel-button"
            >
              Cancel
            </button>
            <button
              type="submit"
              class="submit-order-button"
              :disabled="isSubmitting"
            >
              {{ isSubmitting ? "Submitting..." : "Place Order" }}
            </button>
          </div>
          <p
            v-if="submissionMessage"
            :class="submissionSuccess ? 'success-message' : 'error-message'"
          >
            {{ submissionMessage }}
          </p>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

// --- Your existing categories and allProducts data ---
const categories = [
  { name: "Show All", icon: "https://img.icons8.com/color/48/all.png" },
  { name: "Cakes", icon: "https://img.icons8.com/color/48/birthday-cake.png" },
  {
    name: "Money Bouquet",
    icon: "https://img.icons8.com/emoji/48/money-with-wings.png",
  },
  { name: "Ice cream", icon: "https://img.icons8.com/color/48/ice-cream.png" },
  { name: "Peanut", icon: "https://img.icons8.com/color/48/peanut.png" },
  {
    name: "Small chops",
    icon: "https://img.icons8.com/color/48/french-fries.png",
  },
  { name: "chin chin", icon: "https://img.icons8.com/color/48/doughnut.png" },
];

const allProducts = [
  {
    id: 1,
    name: "Chocolate Cake",
    price: 3500,
    category: "Cakes",
    image: new URL("../assets/img.cake/cake1.jpg", import.meta.url).href,
  },
  {
    id: 2,
    name: "Vanilla Cake",
    price: 3200,
    category: "Cakes",
    image: new URL("../assets/img.cake/cake2.jpg", import.meta.url).href,
  },
  {
    id: 3,
    name: "Strawberry Cake",
    price: 4000,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Strawberry+Cake",
  },
  {
    id: 4,
    name: "Red Velvet Cake",
    price: 4500,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Red+Velvet+Cake",
  },
  {
    id: 5,
    name: "Money Box Bouquet",
    price: 7000,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Money+Box",
  },
  {
    id: 6,
    name: "Cash Flower Wrap",
    price: 8500,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Cash+Wrap",
  },
  {
    id: 7,
    name: "Cone Ice Cream",
    price: 500,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Cone+Ice+Cream",
  },
  {
    id: 8,
    name: "Sundae",
    price: 800,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Sundae",
  },
  {
    id: 9,
    name: "Peanut Bottle",
    price: 1000,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Peanut+Bottle",
  },
  {
    id: 10,
    name: "Roasted Peanut",
    price: 700,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Roasted+Peanut",
  },
  {
    id: 11,
    name: "Spring Rolls",
    price: 1500,
    category: "Small chops",
    image: "https://via.placeholder.com/200x150?text=Spring+Rolls",
  },
  {
    id: 12,
    name: "Samosa",
    price: 1500,
    category: "Small chops",
    image: "https://via.placeholder.com/200x150?text=Samosa",
  },
  {
    id: 13,
    name: "Chin Chin Bowl",
    price: 1000,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Chin+Chin+Bowl",
  },
  {
    id: 14,
    name: "Chin Chin Bag",
    price: 800,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Chin+Chin+Bag",
  },
  {
    id: 15,
    name: "Money Cake",
    price: 10000,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Money+Cake",
  },
  {
    id: 16,
    name: "Ice Cream Tub",
    price: 1200,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Ice+Cream+Tub",
  },
  {
    id: 17,
    name: "Peanut Pack",
    price: 600,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Peanut+Pack",
  },
  {
    id: 18,
    name: "Chops Combo",
    price: 2500,
    category: "Small chops",
    image: "https://via.placeholder.com/200x150?text=Chops+Combo",
  },
  {
    id: 19,
    name: "Birthday Cake",
    price: 5000,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Birthday+Cake",
  },
  {
    id: 20,
    name: "Chin Chin Cup",
    price: 500,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Chin+Chin+Cup",
  },
  {
    id: 21,
    name: "Peanut Jar",
    price: 900,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Peanut+Jar",
  },
  {
    id: 22,
    name: "Chocolate Ice Cream",
    price: 1000,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Chocolate+Ice+Cream",
  },
  {
    id: 23,
    name: "Mini Cake",
    price: 2500,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Mini+Cake",
  },
  {
    id: 24,
    name: "Fancy Money Bouquet",
    price: 12000,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Fancy+Bouquet",
  },
  {
    id: 25,
    name: "Chin Chin Large Pack",
    price: 1500,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Large+Chin+Chin",
  },
  {
    id: 26,
    name: "Cake in a Cup",
    price: 1000,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Cake+Cup",
  },
  {
    id: 27,
    name: "Samosa & Roll Combo",
    price: 1800,
    category: "Small chops",
    image: "https://via.placeholder.com/200x150?text=Combo+Chops",
  },
  {
    id: 28,
    name: "Peanut Snack Bag",
    price: 500,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Peanut+Snack",
  },
  {
    id: 29,
    name: "Ice Cream Cone Deluxe",
    price: 1500,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Deluxe+Cone",
  },
  {
    id: 30,
    name: "Royal Cake",
    price: 8000,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Royal+Cake",
  },
  {
    id: 31,
    name: "Ice Cream Mix Pack",
    price: 1800,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Mix+Ice+Cream",
  },
  {
    id: 32,
    name: "Nutty Chin Chin",
    price: 1200,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Nutty+Chin+Chin",
  },
  {
    id: 33,
    name: "Peanut Sprinkle",
    price: 650,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Sprinkle+Peanut",
  },
  {
    id: 34,
    name: "Heart Cake",
    price: 6000,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Heart+Cake",
  },
  {
    id: 35,
    name: "Ice Cream Surprise",
    price: 1300,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Ice+Cream+Surprise",
  },
  {
    id: 36,
    name: "Crispy Chops",
    price: 2200,
    category: "Small chops",
    image: "https://via.placeholder.com/200x150?text=Crispy+Chops",
  },
  {
    id: 37,
    name: "Luxury Bouquet",
    price: 15000,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Luxury+Bouquet",
  },
  {
    id: 38,
    name: "Classic Chin Chin",
    price: 900,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Classic+Chin+Chin",
  },
  {
    id: 39,
    name: "Money Box Special",
    price: 13000,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Box+Special",
  },
  {
    id: 40,
    name: "Peanut Delight",
    price: 750,
    category: "Peanut",
    image: "https://via.placeholder.com/200x150?text=Peanut+Delight",
  },
  {
    id: 41,
    name: "Creamy Cake",
    price: 4600,
    category: "Cakes",
    image: "https://via.placeholder.com/200x150?text=Creamy+Cake",
  },
  {
    id: 42,
    name: "Ice Cream Twin Pack",
    price: 2000,
    category: "Ice cream",
    image: "https://via.placeholder.com/200x150?text=Twin+Ice+Cream",
  },
  {
    id: 43,
    name: "Mini Chops Box",
    price: 1900,
    category: "Small chops",
    image: "https://via.placeholder.com/200x150?text=Mini+Chops",
  },
  {
    id: 44,
    name: "Money Basket",
    price: 14000,
    category: "Money Bouquet",
    image: "https://via.placeholder.com/200x150?text=Money+Basket",
  },
  {
    id: 45,
    name: "Chin Chin Tub",
    price: 1100,
    category: "chin chin",
    image: "https://via.placeholder.com/200x150?text=Chin+Chin+Tub",
  },
];
// --- End of your existing data ---

const currentCategory = ref("Show All");
const visibleCount = ref(15);
const enlargedImage = ref(null);
const cart = ref([]);
const showCart = ref(false);

// --- New state for the order modal ---
const showOrderModal = ref(false);
const clientName = ref("");
const clientPhone = ref("");
const deliveryLocation = ref("");
const isSubmitting = ref(false);
const submissionMessage = ref("");
const submissionSuccess = ref(false);

// **IMPORTANT: Replace with your actual Formspree endpoint URL**
const FORMSPREE_ENDPOINT = "https://formspree.io/f/manjoape"; // <<< CHANGE THIS!

const filteredItems = computed(() => {
  return currentCategory.value === "Show All"
    ? allProducts
    : allProducts.filter((item) => item.category === currentCategory.value);
});

const visibleItems = computed(() => {
  return filteredItems.value.slice(0, visibleCount.value);
});

const showSeeMore = computed(() => {
  return visibleCount.value < filteredItems.value.length;
});

const cartTotal = computed(() => {
  return cart.value.reduce((total, item) => total + item.price, 0);
});

function filterCategory(category) {
  currentCategory.value = category;
  visibleCount.value = 15;
}

function loadMore() {
  visibleCount.value += 15;
}

function enlargeImage(imageUrl) {
  enlargedImage.value = imageUrl;
}

function addToCart(item, event) {
  cart.value.push(item);

  const img = document.createElement("img");
  img.src = item.image;
  img.className = "fly-image";

  const rect = event.target.getBoundingClientRect();
  img.style.top = `${rect.top}px`;
  img.style.left = `${rect.left}px`;
  img.style.position = "fixed";

  document.body.appendChild(img);
  const cartEl = document.querySelector(".toggle-cart-button");
  const cartRect = cartEl.getBoundingClientRect();

  requestAnimationFrame(() => {
    img.style.transform = `translate(${cartRect.left - rect.left}px, ${
      cartRect.top - rect.top
    }px) scale(0.1)`;
    img.style.opacity = "0";
  });

  setTimeout(() => {
    document.body.removeChild(img);
  }, 700);
}

// --- New functions for the order modal and Formspree submission ---
function openOrderModal() {
  if (cart.value.length === 0) {
    alert("Your cart is empty. Please add items before placing an order.");
    return;
  }
  showCart.value = false; // Close the cart sidebar
  showOrderModal.value = true;
  // Reset form fields and messages on opening
  clientName.value = "";
  clientPhone.value = "";
  deliveryLocation.value = "";
  submissionMessage.value = "";
  submissionSuccess.value = false;
  isSubmitting.value = false;
}

function closeOrderModal() {
  showOrderModal.value = false;
}

async function submitOrder() {
  if (isSubmitting.value) return; // Prevent double submission

  isSubmitting.value = true;
  submissionMessage.value = "";
  submissionSuccess.value = false;

  // Prepare the order data to send to Formspree
  const orderDetails = cart.value
    .map((item) => `${item.name} (₦${item.price})`)
    .join(", ");
  const fullOrderMessage = `
    Client Name: ${clientName.value}
    Phone Number: ${clientPhone.value}
    Delivery Location: ${deliveryLocation.value}

    --- Ordered Items ---
    ${orderDetails}

    Total Amount: ₦${cartTotal.value}
  `;

  try {
    const response = await fetch(FORMSPREE_ENDPOINT, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "application/json",
      },
      body: JSON.stringify({
        name: clientName.value,
        phone: clientPhone.value,
        location: deliveryLocation.value,
        "Order Details": fullOrderMessage, // Formspree will receive this as a field
        "Cart Items (JSON)": JSON.stringify(cart.value), // Useful for structured data
        "Cart Total": cartTotal.value,
        // You can add more fields here if needed for Formspree
      }),
    });

    if (response.ok) {
      submissionSuccess.value = true;
      submissionMessage.value =
        "Order placed successfully! We'll contact you soon.";
      cart.value = []; // Clear the cart after successful order
      // You can add a short delay and then close the modal automatically
      setTimeout(() => {
        closeOrderModal();
      }, 3000);
    } else {
      submissionSuccess.value = false;
      submissionMessage.value = "Failed to place order. Please try again.";
      // Log error response from Formspree if needed
      console.error("Formspree submission error:", await response.json());
    }
  } catch (error) {
    submissionSuccess.value = false;
    submissionMessage.value =
      "An error occurred. Please check your internet and try again.";
    console.error("Network or submission error:", error);
  } finally {
    isSubmitting.value = false;
  }
}
</script>

<style>
/* --- Your existing styles --- */
body {
  background-color: #3a1919;
}
.container {
  max-width: auto;
  margin: auto;
  padding: 1rem;
  right: 0;
}

.heading {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  color: white; /* Added for visibility against dark background */
}

.filter-buttons {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.filter-button {
  display: flex;
  align-items: center;
  padding: 0.5rem 1rem;
  background: #973416;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.filter-button:hover {
  background: #b3431e;
}

.product-grid.five-cols {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 1rem;
}

@media (min-width: 1024px) {
  .product-grid.five-cols {
    grid-template-columns: repeat(5, 1fr);
  }
}

.product-item {
  border: 2px solid #973416;
  border-radius: 8px;
  padding: 5px;
  margin: 0;
  text-align: center;
  transition: box-shadow 0.2s ease;
}

.product-item:hover {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.product-image {
  width: 100%;
  height: 150px; /* Reduce this value as needed */
  object-fit: cover;
  cursor: pointer;
  border-radius: 4px;
}

.product-info {
  margin-top: 2px;
  font-family: "Montserrat", sans-serif;
}
.product-info p {
  padding: 0;
  margin: 0;
}

.add-to-cart-button {
  margin-top: 2px;
  background: #ff9800;
  color: #fff;
  border: none;
  padding: 4px 6px;
  margin: 5px;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.add-to-cart-button:hover {
  background: #00796b;
}

.see-more {
  text-align: center;
  margin-top: 1rem;
}

.see-more-button {
  background: #973416;
  color: white;
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 4px;
  cursor: pointer;
}

.image-modal {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-image {
  max-width: 90%;
  max-height: 90%;
  border-radius: 10px;
}

.cart {
  position: fixed;
  top: 0;
  right: 0;
  width: 320px;
  height: 100vh;
  background: white;
  border-left: 1px solid #ddd;
  padding: 1rem;
  z-index: 1000;
  overflow-y: auto;
  display: flex; /* Added for flexbox layout */
  flex-direction: column; /* Stack items vertically */
}

.close-cart {
  color: #3a1919;
  background: none;
  border: none;
  font-size: 20px;
  float: right;
  cursor: pointer;
  margin: 0;
  padding: 0;
}

.cart-heading {
  margin-top: 0;
  margin-bottom: 1rem;
  font-size: 1rem;
}

.cart-items {
  list-style: none;
  padding: 0;
  margin: 0;
  flex-grow: 1; /* Allows cart items to take up available space */
  overflow-y: auto; /* Scroll cart items if they exceed height */
}

.cart-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.cart-total {
  margin-top: 10px;
  font-weight: bold;
  padding-top: 1rem; /* Space from items */
  border-top: 1px solid #eee; /* Separator */
}

.order-now {
  background: #ff5722;
  color: white;
  border: none;
  padding: 0.6rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  margin-top: 1rem;
  margin-bottom: 1rem;
  width: 100%;
}

.toggle-cart-button {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #009688;
  color: white;
  border: none;
  padding: 0.6rem 1rem;
  border-radius: 999px;
  font-size: 1.2rem;
  cursor: pointer;
  z-index: 1001;
}

.fly-image {
  position: fixed;
  width: 100px;
  height: 200px;
  z-index: 1000;
  transition: transform 3s ease, opacity 3s ease;
  pointer-events: none;
}

/* --- New styles for the order modal --- */
.order-modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1002; /* Higher than cart and image modal */
}

.order-modal-content {
  background: white;
  padding: 20px;
  border-radius: 8px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
}

.order-modal-content h3 {
  margin-top: 0;
  margin-bottom: 1rem;
  font-size: 1.5rem;
}

.form-group {
  margin-bottom: 1rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: bold;
}

.form-group input[type="text"],
.form-group input[type="tel"],
.form-group textarea {
  width: 80% /* calc(100% - 16px) */; /* Account for padding */
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}

.form-group textarea {
  resize: vertical; /* Allow vertical resizing */
}

.order-summary-text {
  font-weight: bold;
  margin-top: 1.5rem;
  margin-bottom: 0.5rem;
}

.order-summary-list {
  list-style-type: disc;
  padding-left: 20px;
  margin-bottom: 1rem;
  max-height: 100px; /* Limit height and add scroll */
  overflow-y: auto;
  border: 1px dashed #eee;
  padding-top: 5px;
  padding-bottom: 5px;
}

.order-summary-total {
  font-size: 1.1em;
  font-weight: bold;
  margin-top: 1rem;
  padding-top: 0.5rem;
  border-top: 1px solid #eee;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 1.5rem;
}

.cancel-button {
  background: #ccc;
  color: #333;
  border: none;
  padding: 0.6rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.cancel-button:hover {
  background: #bbb;
}

.submit-order-button {
  background: #009688;
  color: white;
  border: none;
  padding: 0.6rem 1rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-order-button:hover:not(:disabled) {
  background: #00796b;
}

.submit-order-button:disabled {
  background: #a7d9d5; /* Lighter shade when disabled */
  cursor: not-allowed;
}

.success-message {
  color: green;
  margin-top: 1rem;
  text-align: center;
}

.error-message {
  color: red;
  margin-top: 1rem;
  text-align: center;
}
</style>
