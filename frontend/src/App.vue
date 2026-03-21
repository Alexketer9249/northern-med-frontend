<script setup>
import { ref, onMounted, onUnmounted } from "vue";
import axios from "axios";
// --- NEW: CUSTOMER FORM DATA ---
const customerForm = ref({
  name: "",
  email: "",
  phone: "",
});

// --- CONFIGURATION ---
// Ensure images exist in 'frontend/public/slides/1.jpg', etc.
const bgImages = [
  "/slides/1.jpg",
  "/slides/2.jpg",
  "/slides/3.jpg",
  "/slides/4.jpg",
];

// --- STATE ---
const products = ref([]);
const cart = ref([]);
const categories = ref([
  "Imaging",
  "Surgical",
  "Laboratory",
  "Dental",
  "Consumables",
]);
const activeCategory = ref("");
const searchQuery = ref("");
const isCategoriesOpen = ref(true);
const currentBgIndex = ref(0);
const isSubmitting = ref(false);
const successMessage = ref("");
const error = ref("");
let slideInterval;

// --- API ACTIONS ---
const fetchProducts = async () => {
  try {
    let url = "http://127.0.0.1:8000/api/products/?";
    if (searchQuery.value) url += `search=${searchQuery.value}&`;
    if (activeCategory.value) url += `category=${activeCategory.value}`;

    const response = await axios.get(url);
    products.value = response.data;
  } catch (err) {
    error.value = "Connection error. Ensure backend is running.";
  }
};

// Submits request to Backend (Backend sends the Email)
const submitQuote = async () => {
  if (cart.value.length === 0) return;

  // 1. Validation: Stop if they didn't type an email
  if (!customerForm.value.name || !customerForm.value.email) {
    alert("Please enter your Name and Email to receive the quote.");
    return;
  }

  // 2. Use the REAL data from the form
  const rfqData = {
    institution: customerForm.value.name, // <--- Takes value from Name box
    contact_person: customerForm.value.name,
    email: customerForm.value.email, // <--- Takes value from Email box
    phone: customerForm.value.phone || "N/A",
    details: "Auto-generated Quote Request",
    product_ids: cart.value.map((p) => p.id),
  };

  isSubmitting.value = true;
  successMessage.value = "Sending Request...";

  try {
    await axios.post("http://127.0.0.1:8000/api/rfq/", rfqData);
    successMessage.value = `Quote sent to ${customerForm.value.email}!`;

    // Clear the cart AND the form
    cart.value = [];
    customerForm.value = { name: "", email: "", phone: "" };

    setTimeout(() => (successMessage.value = ""), 5000);
  } catch (err) {
    alert("Failed to send quote. Please try again.");
    successMessage.value = "";
  } finally {
    isSubmitting.value = false;
  }
};

const performSearch = () => {
  fetchProducts();
};

const addToQuote = (product) => {
  if (!cart.value.find((item) => item.id === product.id)) {
    cart.value.push(product);
  } else {
    alert("Item already in quote.");
  }
};

const removeFromQuote = (index) => {
  cart.value.splice(index, 1);
};

const getImageUrl = (imagePath) => {
  if (!imagePath) return null;
  if (imagePath.startsWith("http")) return imagePath;
  return `http://127.0.0.1:8000${imagePath}`;
};

// --- LIFECYCLE ---
onMounted(() => {
  fetchProducts();
  slideInterval = setInterval(() => {
    currentBgIndex.value = (currentBgIndex.value + 1) % bgImages.length;
  }, 6000);
});

onUnmounted(() => {
  clearInterval(slideInterval);
});
</script>

<template>
  <div class="app-layout">
    <!-- BACKGROUND SLIDESHOW -->
    <div class="bg-slideshow">
      <div
        v-for="(img, index) in bgImages"
        :key="img"
        class="bg-slide"
        :style="{ backgroundImage: `url(${img})` }"
        :class="{ active: index === currentBgIndex }"
      ></div>
      <div class="bg-overlay"></div>
    </div>

    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="brand">
        <div class="logo-icon">NM</div>
        <h2>Northern<br />Meditech</h2>
      </div>

      <nav class="nav-links">
        <!-- DROPDOWN HEADER -->
        <div
          class="dropdown-header"
          @click="isCategoriesOpen = !isCategoriesOpen"
        >
          <div class="header-label">
            <!-- STETHOSCOPE ICON -->
            <svg
              class="nav-icon"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path
                d="M4.8 2.3A.3.3 0 1 0 5 2H4a2 2 0 0 0-2 2v5a6 6 0 0 0 6 6v0a6 6 0 0 0 6-6V4a2 2 0 0 0-2-2h-1a.2.2 0 1 0 .3.3"
              />
              <path d="M8 15v6" />
              <path d="M11 22a3 3 0 1 0 0-6 3 3 0 0 0 0 6z" />
            </svg>
            <span>Products</span>
          </div>
          <span class="arrow" :class="{ rotated: isCategoriesOpen }">▼</span>
        </div>

        <!-- DROPDOWN LIST -->
        <transition name="slide">
          <div class="dropdown-content" v-if="isCategoriesOpen">
            <a
              href="#"
              class="sub-link main-sub-link"
              :class="{ active: activeCategory === '' }"
              @click.prevent="selectCategory('')"
            >
              All Inventory
            </a>
            <div class="category-separator">BROWSE CATEGORIES</div>
            <a
              v-for="cat in categories"
              :key="cat"
              href="#"
              class="sub-link"
              :class="{ active: activeCategory === cat }"
              @click.prevent="selectCategory(cat)"
            >
              {{ cat }}
            </a>
          </div>
        </transition>

        <a href="#">🛠 Services</a>
        <a href="#">📞 Contact</a>
      </nav>

      <!-- CART WIDGET -->
      <transition name="fade">
        <div class="cart-widget" v-if="cart.length > 0">
          <div class="cart-header">
            <h3>Quote Bag</h3>
            <span class="badge">{{ cart.length }}</span>
          </div>
          <ul>
            <li v-for="(item, index) in cart" :key="item.id">
              <span>{{ item.name }}</span>
              <button @click="removeFromQuote(index)" class="remove-btn">
                ×
              </button>
            </li>
          </ul>
          <!-- NEW CUSTOMER FORM START -->
          <div class="customer-form">
            <input
              type="text"
              v-model="customerForm.name"
              placeholder="Your Name / Hospital"
              class="form-input"
            />
            <input
              type="email"
              v-model="customerForm.email"
              placeholder="Your Email Address"
              class="form-input"
            />
            <input
              type="tel"
              v-model="customerForm.phone"
              placeholder="Phone Number"
              class="form-input"
            />
          </div>
          <!-- NEW CUSTOMER FORM END -->

         
          /button>
          <button
            @click="submitQuote"
            class="submit-btn"
            :disabled="isSubmitting"
          >
            {{ isSubmitting ? "Processing..." : "Request Price" }}
          </button>
        </div>
      </transition>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="main-content">
      <header class="top-bar">
        <div class="search-container">
          <input
            type="text"
            v-model="searchQuery"
            @keyup.enter="performSearch"
            placeholder="Search equipment..."
          />
          <button @click="performSearch">🔍</button>
        </div>
        <div class="contact-info">📞 +254 700 000 000</div>
      </header>

      <div v-if="successMessage" class="banner success">
        {{ successMessage }}
      </div>
      <div v-if="error" class="banner error">{{ error }}</div>

      <div class="product-grid">
        <div v-for="product in products" :key="product.id" class="product-card">
          <div class="image-wrapper">
            <img
              v-if="product.image"
              :src="getImageUrl(product.image)"
              alt="Product"
            />
            <div v-else class="no-image"><span>No Image</span></div>
            <div class="status-badge" v-if="product.is_available">In Stock</div>
          </div>
          <div class="card-body">
            <span class="category-label">{{ product.category_name }}</span>
            <h3>{{ product.name }}</h3>
            <p class="model-text">Model: {{ product.model_number }}</p>
            <p class="desc-text">{{ product.description }}</p>
            <button @click="addToQuote(product)" class="action-btn">
              Add to Quote
            </button>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
/* --- SLIDESHOW --- */
.bg-slideshow {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: none;
}
.bg-slide {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  opacity: 0;
  transition: opacity 1.5s ease-in-out;
}
.bg-slide.active {
  opacity: 1;
}
/* Clear overlay: 0.3 opacity + 1px blur */
.bg-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(255, 255, 255, 0.3);
  backdrop-filter: blur(1px);
}

/* --- LAYOUT --- */
.app-layout {
  display: flex;
  height: 100vh;
  font-family: "Inter", "Segoe UI", sans-serif;
  position: relative;
  overflow: hidden;
}
.sidebar {
  width: 280px;
  background: #0f172a;
  color: white;
  display: flex;
  flex-direction: column;
  padding: 25px;
  box-shadow: 4px 0 10px rgba(0, 0, 0, 0.1);
  z-index: 10;
  overflow-y: auto;
}
.main-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
  position: relative;
  z-index: 5;
  background: transparent;
}

/* --- BRANDING --- */
.brand {
  display: flex;
  align-items: center;
  margin-bottom: 30px;
}
.logo-icon {
  width: 40px;
  height: 40px;
  background: #0ea5e9;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 1.2rem;
  margin-right: 15px;
}
.brand h2 {
  font-size: 1.2rem;
  line-height: 1.2;
  margin: 0;
  color: #f8fafc;
}

/* --- NAVIGATION --- */
.nav-links a {
  display: block;
  padding: 12px 15px;
  margin-bottom: 5px;
  color: #94a3b8;
  text-decoration: none;
  border-radius: 6px;
  transition: all 0.2s;
}
.nav-links a:hover {
  background: #1e293b;
  color: white;
}

/* Dropdown Header Styling */
.dropdown-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 15px;
  color: #94a3b8;
  cursor: pointer;
  border-radius: 6px;
  font-weight: 600;
  transition: background 0.2s;
  margin-top: 5px;
}
.dropdown-header:hover {
  background: rgba(255, 255, 255, 0.1);
  color: white;
}

/* Icon & Text Grouping */
.header-label {
  display: flex;
  align-items: center;
  gap: 12px;
}
.nav-icon {
  width: 20px;
  height: 20px;
  min-width: 20px;
  color: #0ea5e9;
  stroke-width: 2px;
}

.arrow {
  font-size: 0.7rem;
  transition: transform 0.3s ease;
}
.arrow.rotated {
  transform: rotate(180deg);
}

.dropdown-content {
  padding-left: 10px;
  margin-bottom: 10px;
  border-left: 1px solid #1e293b;
  margin-left: 15px;
  margin-top: 5px;
}
.sub-link {
  font-size: 0.9rem !important;
}
.sub-link.active {
  color: #0ea5e9;
  font-weight: bold;
}
.main-sub-link {
  font-weight: 600;
  color: #e2e8f0 !important;
}
.category-separator {
  font-size: 0.65rem;
  color: #64748b;
  font-weight: bold;
  letter-spacing: 1px;
  margin: 15px 0 5px 15px;
  text-transform: uppercase;
}

/* --- HEADER & CONTENT --- */
.top-bar {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  padding: 20px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid rgba(226, 232, 240, 0.5);
  position: sticky;
  top: 0;
  z-index: 5;
}
.search-container {
  display: flex;
  background: rgba(255, 255, 255, 0.8);
  padding: 8px 15px;
  border-radius: 50px;
  width: 400px;
  border: 1px solid #e2e8f0;
}
.search-container input {
  border: none;
  background: transparent;
  flex: 1;
  outline: none;
  font-size: 0.95rem;
}
.search-container button {
  border: none;
  background: none;
  cursor: pointer;
}
.contact-info {
  color: #64748b;
  font-weight: 600;
  font-size: 0.9rem;
}

.product-grid {
  padding: 40px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 30px;
}
.product-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
  transition: transform 0.2s, box-shadow 0.2s;
  border: 1px solid #f1f5f9;
}
.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}
.image-wrapper {
  height: 180px;
  position: relative;
  background: #e2e8f0;
  overflow: hidden;
}
.image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.no-image {
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #94a3b8;
}
.status-badge {
  position: absolute;
  top: 10px;
  right: 10px;
  background: rgba(255, 255, 255, 0.9);
  color: #166534;
  font-size: 0.75rem;
  padding: 4px 8px;
  border-radius: 20px;
  font-weight: bold;
}
.card-body {
  padding: 20px;
}
.category-label {
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #0ea5e9;
  font-weight: bold;
}
h3 {
  margin: 8px 0;
  font-size: 1.15rem;
  color: #0f172a;
}
.model-text {
  font-size: 0.85rem;
  color: #64748b;
  margin-bottom: 10px;
}
.desc-text {
  font-size: 0.9rem;
  color: #334155;
  line-height: 1.5;
  margin-bottom: 20px;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.action-btn {
  width: 100%;
  padding: 12px;
  background: #0f172a;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}
.action-btn:hover {
  background: #334155;
}

.cart-widget {
  background: #1e293b;
  border-radius: 12px;
  padding: 20px;
  margin-top: auto;
  border: 1px solid #334155;
}
.cart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 15px;
  border-bottom: 1px solid #334155;
  padding-bottom: 10px;
}
.cart-header h3 {
  margin: 0;
  font-size: 0.95rem;
  color: #0ea5e9;
}
.badge {
  background: #0ea5e9;
  color: white;
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 0.75rem;
  font-weight: bold;
}
.cart-widget ul {
  padding: 0;
  list-style: none;
  margin-bottom: 15px;
  max-height: 150px;
  overflow-y: auto;
}
.cart-widget li {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  padding: 8px 0;
  border-bottom: 1px dashed #334155;
  color: #cbd5e1;
}
.remove-btn {
  background: none;
  border: none;
  color: #ef4444;
  font-size: 1.2rem;
  cursor: pointer;
  line-height: 1;
}
.submit-btn {
  width: 100%;
  background: #0ea5e9;
  border: none;
  padding: 12px;
  border-radius: 8px;
  color: white;
  font-weight: bold;
  cursor: pointer;
}
.submit-btn:hover {
  background: #0284c7;
}
.submit-btn:disabled {
  background: #64748b;
  cursor: not-allowed;
}
.banner {
  padding: 15px;
  margin: 20px 40px 0 40px;
  border-radius: 8px;
  font-weight: 600;
}
.banner.success {
  background: #dcfce7;
  color: #15803d;
  border: 1px solid #bbf7d0;
}
.banner.error {
  background: #fee2e2;
  color: #b91c1c;
  border: 1px solid #fecaca;
}
/* --- FORM STYLES --- */
.customer-form {
  margin-top: 15px;
  margin-bottom: 10px;
  border-top: 1px dashed #334155;
  padding-top: 15px;
}

.form-input {
  width: 100%;
  padding: 10px;
  margin-bottom: 8px;
  border-radius: 4px;
  border: 1px solid #334155;
  background: #0f172a; /* Matches dark theme */
  color: white;
  font-size: 0.85rem;
}

.form-input::placeholder {
  color: #64748b;
}

.form-input:focus {
  outline: none;
  border-color: #0ea5e9;
}
</style>
