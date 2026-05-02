<template>
  <div class="register-page d-flex align-items-center justify-content-center min-vh-100">
    <div class="container">
      <div class="row justify-content-center">
        <div class="col-md-6 col-lg-5">
          <div class="glass-panel p-5 fade-in-up">
            <div class="text-center mb-4">
              <i class="bi bi-droplet-fill fs-1 text-primary"></i>
              <h2 class="fw-bold mt-2" style="color: var(--primary-color);">Join MAD Herbal</h2>
              <p class="text-muted">Create an account to start ordering our homemade organic soaps.</p>
            </div>
            
            <form @submit.prevent="handleRegister">
              <div class="mb-3">
                <label class="mad-label">Full Name</label>
                <input type="text" class="form-control mad-input" v-model="form.name" required placeholder="John Doe" />
              </div>
              
              <div class="mb-3">
                <label class="mad-label">Phone Number</label>
                <input type="tel" class="form-control mad-input" v-model="form.number" required placeholder="+1 234 567 890" />
              </div>
              
              <div class="mb-3">
                <label class="mad-label">Email Address</label>
                <input type="email" class="form-control mad-input" v-model="form.email" required placeholder="john@example.com" />
              </div>
              
              <div class="mb-3">
                <label class="mad-label">Password</label>
                <input type="password" class="form-control mad-input" v-model="form.password" required placeholder="••••••••" />
              </div>
              
              <div class="mb-4">
                <label class="mad-label">Confirm Password</label>
                <input type="password" class="form-control mad-input" v-model="form.confirmPassword" required placeholder="••••••••" />
                <div v-if="error" class="text-danger mt-2 small fw-bold">{{ error }}</div>
              </div>
              
              <button type="submit" class="btn btn-mad w-100 py-3 rounded-pill fs-5">Register Now</button>
            </form>
            
            <div class="text-center mt-4">
              <p class="mb-0">Already have an account? <router-link to="/" class="text-primary fw-bold text-decoration-none">Back to Home</router-link></p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

export default {
  name: 'Register',
  setup() {
    const router = useRouter()
    const error = ref('')
    const form = ref({
      name: '',
      number: '',
      email: '',
      password: '',
      confirmPassword: ''
    })

    const handleRegister = () => {
      error.value = ''
      if (form.value.password !== form.value.confirmPassword) {
        error.value = 'Passwords do not match!'
        return
      }
      
      // Save to localStorage as a mock database
      const userData = {
        name: form.value.name,
        email: form.value.email,
        number: form.value.number
      }
      localStorage.setItem('madUser', JSON.stringify(userData))
      
      // Dispatch custom event to update Navbar
      window.dispatchEvent(new Event('user-login'))
      
      // Redirect to home
      router.push('/')
    }

    return { form, handleRegister, error }
  }
}
</script>

<style scoped lang="scss">
.register-page {
  background: linear-gradient(135deg, rgba(252, 249, 242, 0.8) 0%, rgba(138, 154, 91, 0.3) 100%), url('https://images.unsplash.com/photo-1600857062241-98e5dba7f214?auto=format&fit=crop&q=80') no-repeat center center/cover;
  padding-top: 80px;
  padding-bottom: 80px;
}
</style>
