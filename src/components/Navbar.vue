<template>
  <nav class="navbar navbar-expand-lg fixed-top glass-panel m-3">
    <div class="container">
      <router-link class="navbar-brand d-flex align-items-center" to="/">
        <i class="bi bi-droplet-half text-primary fs-3 me-2"></i>
        <span class="fw-bold fs-4" style="font-family: 'Playfair Display', serif; color: var(--primary-color);">MAD</span>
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
        <div class="d-flex align-items-center">
          <template v-if="isLoggedIn">
            <span class="me-3 fw-bold text-primary">Hi, {{ userName }}</span>
            <button @click="logout" class="btn btn-outline-mad btn-sm">Logout</button>
          </template>
          <template v-else>
            <router-link class="btn btn-mad rounded-pill px-4" to="/register">Sign Up</router-link>
          </template>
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
</style>
