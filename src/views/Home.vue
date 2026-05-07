<template>
  <div class="home-wrapper">
    <Navbar />
    
    <!-- Hero Section -->
    <section class="hero-section position-relative d-flex align-items-center min-vh-100 overflow-hidden">
      <div class="container position-relative z-2">
        <div class="row align-items-center">
          <div class="col-lg-6 text-center text-lg-start fade-in-up position-relative z-3">
            <span class="badge bg-white text-primary px-3 py-2 rounded-pill mt-5 mb-4 shadow-sm fw-bold">100% Organic & Handmade</span>
            <h1 class="display-3 fw-bold mb-4" style="color: var(--primary-color);">
              Nature's Touch for<br/>Your Skin.
            </h1>
            <p class="lead mb-5 text-muted pe-lg-5">
              Experience the luxury of pure, handcrafted herbal soaps. Crafted with love, infused with nature's finest ingredients.
            </p>
            <div class="d-flex flex-wrap gap-3 justify-content-center justify-content-lg-start">
              <button type="button" class="btn btn-mad btn-lg px-5 rounded-pill" data-bs-toggle="modal" data-bs-target="#contactModal">Shop Now</button>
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
                <div class="d-flex justify-content-center align-items-center px-3">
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
            <button type="button" class="btn btn-mad btn-lg px-5 rounded-pill" data-bs-toggle="modal" data-bs-target="#contactModal">Discover More</button>
          </div>
        </div>
      </div>
    </section>



    <!-- Contact Modal -->
    <div class="modal fade" id="contactModal" tabindex="-1" aria-labelledby="contactModalLabel" aria-hidden="true">
      <div class="modal-dialog modal-dialog-centered modal-sm">
        <div class="modal-content border-0 rounded-4 shadow-lg p-3" style="background-color: var(--bg-color);">
          <div class="modal-header border-0 pb-0">
            <h4 class="modal-title fw-bold text-center w-100" id="contactModalLabel" style="color: var(--primary-color); font-family: 'Playfair Display', serif;">Connect With Us</h4>
            <button type="button" class="btn-close position-absolute top-0 end-0 m-3 shadow-none" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>
          <div class="modal-body text-center pt-2 pb-4">
            <p class="text-muted small mb-4">How would you like to reach out?</p>
            <div class="d-flex flex-column gap-3 px-3">
              <a href="https://wa.me/917228007501?text=Hello" target="_blank" class="btn btn-success btn-lg rounded-pill d-flex align-items-center justify-content-center gap-2 shadow-sm">
                <i class="bi bi-whatsapp fs-5"></i> WhatsApp
              </a>
              <a href="tel:+917228007501" class="btn btn-mad btn-lg rounded-pill d-flex align-items-center justify-content-center gap-2 shadow-sm">
                <i class="bi bi-telephone fs-5"></i> Call Us
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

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
