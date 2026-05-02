<template>
  <div class="home-wrapper">
    <Navbar />
    
    <!-- Hero Section -->
    <section class="hero-section position-relative d-flex align-items-center min-vh-100 overflow-hidden">
      <div class="container position-relative z-2">
        <div class="row align-items-center">
          <div class="col-lg-6 text-center text-lg-start fade-in-up">
            <span class="badge bg-white text-primary px-3 py-2 rounded-pill mb-4 shadow-sm fw-bold">100% Organic & Handmade</span>
            <h1 class="display-3 fw-bold mb-4" style="color: var(--primary-color);">
              Nature's Touch for<br/>Your Skin.
            </h1>
            <p class="lead mb-5 text-muted pe-lg-5">
              Experience the luxury of pure, handcrafted herbal soaps. Crafted with love, infused with nature's finest ingredients.
            </p>
            <div class="d-flex flex-wrap gap-3 justify-content-center justify-content-lg-start">
              <a href="#products" class="btn btn-mad btn-lg px-5">Shop Now</a>
              <a href="#about" class="btn btn-outline-mad btn-lg px-5">Our Story</a>
            </div>
          </div>
          <div class="col-lg-6 mt-5 mt-lg-0 text-center fade-in-up delay-200">
            <div class="hero-image-wrapper position-relative inline-block">
              <div class="blob-bg"></div>
              <img src="../assets/images/hero.png" alt="MAD Herbal Soap" class="img-fluid rounded-circle shadow-lg hero-img" />
              
              <!-- Floating badges -->
              <div class="floating-badge badge-1 glass-panel">
                <i class="bi bi-stars text-warning mb-1 fs-4"></i>
                <div class="fw-bold text-dark">Premium Quality</div>
              </div>
              <div class="floating-badge badge-2 glass-panel">
                <i class="bi bi-flower1 text-success mb-1 fs-4"></i>
                <div class="fw-bold text-dark">100% Vegan</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Categories / Products Section -->
    <section id="products" class="py-5 bg-white">
      <div class="container py-5">
        <div class="text-center mb-5 fade-in-up">
          <h6 class="text-success fw-bold text-uppercase tracking-wide">Our Collection</h6>
          <h2 class="display-5 fw-bold" style="color: var(--primary-color);">Handmade Soap Categories</h2>
          <div class="mx-auto mt-3 rounded-pill bg-success" style="width: 60px; height: 4px;"></div>
        </div>
        
        <div class="row g-4">
          <div class="col-md-4 fade-in-up delay-100" v-for="(product, index) in products" :key="index">
            <div class="product-card card h-100 border-0 shadow-sm rounded-4 overflow-hidden">
              <div class="img-container position-relative overflow-hidden">
                <img :src="product.image" class="card-img-top" :alt="product.name">
                <div class="overlay d-flex align-items-center justify-content-center">
                  <button class="btn btn-mad rounded-circle p-3" @click="handleOrder(product)">
                    <i class="bi bi-cart-plus fs-4"></i>
                  </button>
                </div>
              </div>
              <div class="card-body text-center p-4">
                <h4 class="fw-bold card-title mb-2" style="font-family: 'Playfair Display', serif; color: var(--primary-color);">{{ product.name }}</h4>
                <p class="text-muted small mb-3">{{ product.desc }}</p>
                <div class="d-flex justify-content-between align-items-center px-3">
                  <span class="fs-4 fw-bold text-dark">₹{{ product.price }}</span>
                  <div class="text-warning">
                    <i class="bi bi-star-fill"></i>
                    <i class="bi bi-star-fill"></i>
                    <i class="bi bi-star-fill"></i>
                    <i class="bi bi-star-fill"></i>
                    <i class="bi bi-star-half"></i>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-5" style="background-color: var(--bg-color);">
      <div class="container py-5">
        <div class="row align-items-center g-5">
          <div class="col-lg-6 fade-in-up">
            <div class="position-relative">
              <img src="../assets/images/hero.png" alt="About MAD" class="img-fluid rounded-4 shadow-lg" style="object-fit: cover; height: 500px; width: 100%;">
              <div class="position-absolute bottom-0 start-0 translate-middle-x mb-5 glass-panel p-4 rounded-4 text-center">
                <h3 class="fw-bold text-primary mb-0">100%</h3>
                <p class="mb-0 fw-semibold text-dark">Natural Ingredients</p>
              </div>
            </div>
          </div>
          <div class="col-lg-6 fade-in-up delay-200">
            <h6 class="text-success fw-bold text-uppercase tracking-wide">About MAD Herbal</h6>
            <h2 class="display-5 fw-bold mb-4" style="color: var(--primary-color);">The secret to naturally glowing skin.</h2>
            <p class="lead text-muted mb-4">
              At MAD Herbal, we believe in the healing power of nature. Every bar of soap is meticulously handcrafted using traditional cold-process methods, ensuring that the natural glycerin and therapeutic properties of our herbal ingredients are preserved.
            </p>
            <ul class="list-unstyled mb-5">
              <li class="mb-3 d-flex align-items-center">
                <i class="bi bi-check-circle-fill text-success fs-4 me-3"></i>
                <span class="fs-5 text-dark">Free from harsh chemicals & parabens</span>
              </li>
              <li class="mb-3 d-flex align-items-center">
                <i class="bi bi-check-circle-fill text-success fs-4 me-3"></i>
                <span class="fs-5 text-dark">Cruelty-free and environmentally friendly</span>
              </li>
              <li class="mb-3 d-flex align-items-center">
                <i class="bi bi-check-circle-fill text-success fs-4 me-3"></i>
                <span class="fs-5 text-dark">Rich in essential oils and natural extracts</span>
              </li>
            </ul>
            <button class="btn btn-mad btn-lg px-5 rounded-pill">Discover More</button>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Section -->
    <section class="py-5 bg-white">
      <div class="container py-5">
        <div class="row text-center g-4">
          <div class="col-md-4 fade-in-up delay-100">
            <div class="p-4">
              <div class="icon-circle bg-light text-primary mx-auto mb-4 d-flex align-items-center justify-content-center" style="width: 80px; height: 80px; border-radius: 50%;">
                <i class="bi bi-truck fs-1"></i>
              </div>
              <h4 class="fw-bold">Free Shipping</h4>
              <p class="text-muted">On all orders over ₹499 across India.</p>
            </div>
          </div>
          <div class="col-md-4 fade-in-up delay-200">
            <div class="p-4">
              <div class="icon-circle bg-light text-primary mx-auto mb-4 d-flex align-items-center justify-content-center" style="width: 80px; height: 80px; border-radius: 50%;">
                <i class="bi bi-shield-check fs-1"></i>
              </div>
              <h4 class="fw-bold">Secure Payment</h4>
              <p class="text-muted">100% secure payment gateways.</p>
            </div>
          </div>
          <div class="col-md-4 fade-in-up delay-300">
            <div class="p-4">
              <div class="icon-circle bg-light text-primary mx-auto mb-4 d-flex align-items-center justify-content-center" style="width: 80px; height: 80px; border-radius: 50%;">
                <i class="bi bi-arrow-return-left fs-1"></i>
              </div>
              <h4 class="fw-bold">Easy Returns</h4>
              <p class="text-muted">7-day return policy for unused products.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <Footer />
  </div>
</template>

<script>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import Navbar from '../components/Navbar.vue'
import Footer from '../components/Footer.vue'

// Import images
import imgLavender from '../assets/images/lavender.png'
import imgCharcoal from '../assets/images/charcoal.png'
import imgTurmeric from '../assets/images/turmeric.png'

export default {
  name: 'Home',
  components: {
    Navbar,
    Footer
  },
  setup() {
    const router = useRouter()
    
    const products = ref([
      {
        name: 'Lavender Calming',
        desc: 'Soothe your senses with pure lavender essential oils. Perfect for a relaxing evening bath.',
        price: 199,
        image: imgLavender
      },
      {
        name: 'Activated Charcoal',
        desc: 'Deep cleanse your pores with organic activated charcoal. Ideal for oily and acne-prone skin.',
        price: 249,
        image: imgCharcoal
      },
      {
        name: 'Turmeric Honey Glow',
        desc: 'Achieve a radiant glow with the healing properties of turmeric and raw organic honey.',
        price: 220,
        image: imgTurmeric
      }
    ])

    const handleOrder = (product) => {
      const user = localStorage.getItem('madUser')
      if (!user) {
        alert('Please register/login to place an order!')
        router.push('/register')
      } else {
        alert(`Yay! ${product.name} has been added to your cart.\nWe will process the database connectivity soon!`)
      }
    }

    return { products, handleOrder }
  }
}
</script>

<style scoped lang="scss">
.home-wrapper {
  background-color: var(--bg-color);
}

.hero-section {
  background: radial-gradient(circle at 80% 20%, rgba(138, 154, 91, 0.15) 0%, transparent 40%),
              radial-gradient(circle at 20% 80%, rgba(212, 175, 55, 0.1) 0%, transparent 40%);
  padding-top: 80px; // For fixed navbar
}

.hero-img {
  max-width: 450px;
  width: 100%;
  position: relative;
  z-index: 2;
  animation: float 6s ease-in-out infinite;
}

.blob-bg {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 500px;
  height: 500px;
  background: var(--secondary-color);
  opacity: 0.2;
  filter: blur(60px);
  border-radius: 50%;
  z-index: 1;
  animation: pulse 8s infinite alternate;
}

.floating-badge {
  position: absolute;
  padding: 15px 25px;
  border-radius: 15px;
  z-index: 3;
  text-align: center;
  
  &.badge-1 {
    top: 10%;
    left: -10%;
    animation: float 5s ease-in-out infinite alternate;
  }
  
  &.badge-2 {
    bottom: 10%;
    right: -5%;
    animation: float 7s ease-in-out infinite alternate-reverse;
  }
}

.tracking-wide {
  letter-spacing: 2px;
}

.product-card {
  transition: var(--transition);
  
  .img-container {
    height: 300px;
    
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.6s ease;
    }
    
    .overlay {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(44, 76, 59, 0.4);
      opacity: 0;
      transition: var(--transition);
      backdrop-filter: blur(2px);
      
      .btn {
        transform: translateY(20px);
        transition: var(--transition);
      }
    }
  }
  
  &:hover {
    transform: translateY(-10px);
    box-shadow: 0 15px 35px rgba(0,0,0,0.1) !important;
    
    .img-container {
      img {
        transform: scale(1.1);
      }
      .overlay {
        opacity: 1;
        .btn {
          transform: translateY(0);
        }
      }
    }
  }
}

@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
  100% { transform: translateY(0px); }
}

@keyframes pulse {
  0% { transform: translate(-50%, -50%) scale(1); }
  100% { transform: translate(-50%, -50%) scale(1.1); }
}

@media (max-width: 991px) {
  .floating-badge {
    display: none;
  }
  .hero-img {
    max-width: 300px;
  }
}
</style>
