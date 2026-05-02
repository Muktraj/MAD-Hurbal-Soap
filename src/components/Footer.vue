<template>
  <footer class="footer mt-auto py-5" style="background-color: var(--primary-color); color: var(--bg-color);">
    <div class="container text-center text-md-start">
      <div class="row align-items-center">
        <div class="col-md-4 mb-4 mb-md-0">
          <div class="d-flex align-items-center justify-content-center justify-content-md-start mb-3">
            <i class="bi bi-droplet-fill text-accent fs-2 me-2" style="color: var(--accent-color);"></i>
            <span class="fw-bold fs-3" style="font-family: 'Playfair Display', serif;">MAD Herbal</span>
          </div>
          <p class="text-white-50">Pure, natural, and handcrafted herbal soaps for your healthy skin.</p>
        </div>
        <div class="col-md-4 mb-4 mb-md-0 text-center">
          <h5 class="fw-bold mb-3" style="font-family: 'Playfair Display', serif;">Quick Links</h5>
          <ul class="list-unstyled">
            <li><router-link to="/" class="text-white-50 text-decoration-none hover-white">Home</router-link></li>
            <li><a href="#products" class="text-white-50 text-decoration-none hover-white">Products</a></li>
            <li><a href="#about" class="text-white-50 text-decoration-none hover-white">About Us</a></li>
          </ul>
        </div>
        <div class="col-md-4 text-center text-md-end">
          <h5 class="fw-bold mb-3" style="font-family: 'Playfair Display', serif;">Connect</h5>
          <div class="d-flex justify-content-center justify-content-md-end gap-3">
            <a href="#" class="text-white fs-4 hover-accent"><i class="bi bi-instagram"></i></a>
            <a href="#" class="text-white fs-4 hover-accent"><i class="bi bi-facebook"></i></a>
            <a href="#" class="text-white fs-4 hover-accent"><i class="bi bi-twitter-x"></i></a>
          </div>
        </div>
      </div>
      <hr class="my-4 border-light opacity-25" />
      <div class="text-center text-white-50">
        <small>&copy; {{ new Date().getFullYear() }} MAD Herbal Soap. All rights reserved.</small>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.hover-white:hover {
  color: white !important;
}
.hover-accent:hover {
  color: var(--accent-color) !important;
  transform: translateY(-3px);
  display: inline-block;
  transition: all 0.3s ease;
}
</style>
