<template>
  <nav class="navbar navbar-expand-lg fixed-top glass-panel m-3">
    <div class="container">
      <router-link class="navbar-brand d-flex align-items-center" to="/">
        <img src="../assets/images/logo.jpeg" alt="MAD Logo" style="height: 45px; width: auto;" class="me-2">
        <div class="d-flex flex-column justify-content-center">
          <span class="fw-bold fs-4" style="font-family: 'Playfair Display', serif; color: var(--primary-color); line-height: 1;">MAD</span>
          <span class="text-muted fw-semibold text-uppercase" style="font-size: 0.65rem; letter-spacing: 1px;">Hurbal Soap</span>
        </div>
      </router-link>
      <button class="navbar-toggler border-0 shadow-none" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav mx-auto">
          <li class="nav-item">
            <router-link class="nav-link px-3 fw-semibold text-dark" to="/">Home</router-link>
          </li>
          <li class="nav-item">
            <a class="nav-link px-3 fw-semibold text-dark" href="#products">Products</a>
          </li>
          <li class="nav-item">
            <a class="nav-link px-3 fw-semibold text-dark" href="#about">About</a>
          </li>
        </ul>
        <div class="d-flex justify-content-center align-items-center mt-3 mt-lg-0 gap-3">
          <a href="https://www.instagram.com/mad_hurbal_soap?utm_source=qr&igsh=MW0xYWViaW4yaHhrMw==" target="_blank" class="text-dark fs-5 social-icon" title="Instagram"><i class="bi bi-instagram"></i></a>
          <a href="https://www.youtube.com/@your_youtube_channel/" target="_blank" class="text-dark fs-5 social-icon" title="YouTube"><i class="bi bi-youtube"></i></a>
          <a href="https://wa.me/917228007501?text=Hello" target="_blank" class="text-dark fs-5 social-icon" title="WhatsApp"><i class="bi bi-whatsapp"></i></a>
          <a href="https://www.facebook.com/your_facebook_page/" target="_blank" class="text-dark fs-5 social-icon" title="Facebook"><i class="bi bi-facebook"></i></a>
          <a href="tel:+917228007501" class="text-dark fs-5 social-icon" title="Call Us"><i class="bi bi-telephone"></i></a>
        </div>
      </div>
    </div>
  </nav>
</template>

<script>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'

export default {
  name: 'Navbar',
  setup() {
    const isLoggedIn = ref(false)
    const userName = ref('')
    const router = useRouter()

    const checkLogin = () => {
      const user = localStorage.getItem('madUser')
      if (user) {
        isLoggedIn.value = true
        userName.value = JSON.parse(user).name
      } else {
        isLoggedIn.value = false
        userName.value = ''
      }
    }

    const logout = () => {
      localStorage.removeItem('madUser')
      checkLogin()
      router.push('/')
    }

    onMounted(() => {
      checkLogin()
      // Listen for custom login event
      window.addEventListener('user-login', checkLogin)
    })

    return { isLoggedIn, userName, logout }
  }
}
</script>

<style scoped lang="scss">
.navbar {
  transition: var(--transition);
  z-index: 1000;
  border-radius: 50px;
  
  .nav-link {
    position: relative;
    &::after {
      content: '';
      position: absolute;
      width: 0;
      height: 2px;
      bottom: 0;
      left: 50%;
      background-color: var(--primary-color);
      transition: var(--transition);
      transform: translateX(-50%);
    }
    &:hover::after {
      width: 80%;
    }
  }
}

.social-icon {
  transition: transform 0.3s ease, color 0.3s ease;
  
  &:hover {
    transform: scale(1.1);
    color: var(--primary-color) !important;
  }
}
</style>
