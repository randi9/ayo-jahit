<template>
  <div class="layout">
    <header :class="{ 'scrolled': isScrolled }">
      <div class="container nav-container">
        <NuxtLink to="/" class="logo">AYO JAHIT</NuxtLink>
        <nav>
          <ul class="nav-links">
            <li><NuxtLink to="/">Home</NuxtLink></li>
            <li><NuxtLink to="/gallery">Galeri</NuxtLink></li>
            <li><NuxtLink to="/services">Layanan</NuxtLink></li>
            <li><NuxtLink to="/about">Tentang Kami</NuxtLink></li>
            <li><NuxtLink to="/contact" class="btn-nav">Kontak</NuxtLink></li>
          </ul>
        </nav>
      </div>
    </header>

    <main>
      <slot />
    </main>

    <footer>
      <div class="container footer-content">
        <div class="footer-col">
          <h3>AYO JAHIT</h3>
          <p>Jasa jahit custom profesional untuk segala kebutuhan busana Anda.</p>
        </div>
        <div class="footer-col">
          <h4>Link Cepat</h4>
          <ul>
            <li><NuxtLink to="/">Home</NuxtLink></li>
            <li><NuxtLink to="/gallery">Galeri</NuxtLink></li>
            <li><NuxtLink to="/about">Tentang</NuxtLink></li>
          </ul>
        </div>
        <div class="footer-col">
          <h4>Hubungi Kami</h4>
          <p>WhatsApp: +62 812 3456 7890</p>
          <p>Instagram: @ayojahit</p>
          <p>Email: hello@ayojahit.com</p>
        </div>
      </div>
      <div class="footer-bottom">
        <div class="container">
          <p>&copy; 2026 Ayo Jahit. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 1.5rem 0;
  transition: all 0.3s ease;
  background: transparent;
  color: white;
}

header.scrolled {
  background: white;
  color: var(--color-primary);
  padding: 1rem 0;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.nav-links {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-links a {
  font-size: 0.95rem;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.nav-links a:hover {
  color: var(--color-secondary);
}

.btn-nav {
  border: 1px solid currentColor;
  padding: 0.5rem 1.5rem;
  border-radius: 4px;
}

.btn-nav:hover {
  background: var(--color-primary);
  color: white;
  border-color: var(--color-primary);
}

/* Footer */
footer {
  background-color: var(--color-primary);
  color: white;
  padding-top: 5rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 3rem;
  padding-bottom: 4rem;
}

.footer-col h3 {
  color: white;
  margin-bottom: 1.5rem;
}

.footer-col h4 {
  color: var(--color-secondary);
  font-size: 1.1rem;
  margin-bottom: 1.5rem;
  text-transform: uppercase;
}

.footer-col ul li {
  margin-bottom: 0.8rem;
}

.footer-col p {
  opacity: 0.8;
  margin-bottom: 0.8rem;
}

.footer-bottom {
  border-top: 1px solid rgba(255,255,255,0.1);
  padding: 1.5rem 0;
  text-align: center;
  font-size: 0.9rem;
  opacity: 0.6;
}

/* Mobile Nav (simplified) */
@media (max-width: 768px) {
  .nav-links { display: none; } /* Add hamburger menu ideally */
}
</style>
