<script setup>
import { ref } from 'vue'

const originalItems = [
  { id: 7, image: '/images/gamis-model-1.png', category: 'Evening Gowns', title: 'Gamis Modern Two-Tone' },
  { id: 1, image: '/images/gallery-1.png', category: 'Evening Gowns', title: 'Elegant Silk Gown' },
  { id: 2, image: '/images/gallery-2.png', category: 'Bespoke Suits', title: 'Classic Wool Suit' },
  { id: 3, image: '/images/gallery-3.png', category: 'Modern Batik', title: 'Vibrant Batik Dress' }
]

// Duplicate items to simulate infinite scrolling length
const galleryItems = originalItems.concat(originalItems, originalItems).map((item, index) => ({
  ...item,
  uniqueKey: `${item.id}-${index}`
}))

const scrollContainer = ref(null)

const scroll = (direction) => {
  if (scrollContainer.value) {
    const { scrollLeft, scrollWidth, clientWidth } = scrollContainer.value
    const cardWidth = 332 // 300px width + 32px gap approximately
    const tolerance = 10

    if (direction === 'left') {
      if (scrollLeft <= tolerance) {
        // If at the start, jump to the end
        scrollContainer.value.scrollTo({ left: scrollWidth, behavior: 'smooth' })
      } else {
        scrollContainer.value.scrollBy({ left: -cardWidth, behavior: 'smooth' })
      }
    } else {
      if (scrollLeft + clientWidth >= scrollWidth - tolerance) {
        // If at the end, jump to the start
        scrollContainer.value.scrollTo({ left: 0, behavior: 'smooth' })
      } else {
        scrollContainer.value.scrollBy({ left: cardWidth, behavior: 'smooth' })
      }
    }
  }
}

const testimonials = [
  { id: 1, name: 'Sari Rahmawati', text: 'Hasil jahitannya sangat rapi dan pas di badan. Pelayanannya juga ramah banget!', role: 'Regular Customer' },
  { id: 2, name: 'Budi Santoso', text: 'Saya pesan jas untuk pernikahan, hasilnya luar biasa. Sangat detail dan premium.', role: 'Groom' },
  { id: 3, name: 'Dina Kusuma', text: 'Suka sekali dengan desain batiknya. Modern tapi tetap elegan. Terima kasih Ayo Jahit!', role: 'Fashion Enthusiast' }
]
</script>

<template>
  <div>
    <!-- Hero Section -->
    <section class="hero">
      <div class="hero-overlay"></div>
      <div class="hero-content container">
        <span class="hero-subtitle">Premium Custom Tailoring</span>
        <h1 class="hero-title">Wujudkan Busana <br>Impian Anda</h1>
        <p class="hero-desc">Layanan jahit custom eksklusif dengan detail sempurna dan bahan berkualitas tinggi. Kami menjahit cerita Anda menjadi busana yang elegan.</p>
        <div class="hero-cta">
          <NuxtLink to="/contact" class="btn btn-primary">Konsultasi Sekarang</NuxtLink>
          <NuxtLink to="/gallery" class="btn btn-outline-light">Lihat Koleksi</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Intro / Philosophy Section -->
    <section class="intro section-padding">
      <div class="container intro-grid">
        <div class="intro-text">
          <h2>Kualitas Jahitan <br>Tanpa Kompromi</h2>
          <p>Di Ayo Jahit, kami percaya bahwa setiap jahitan menceritakan sebuah kisah. Dengan pengalaman bertahun-tahun, kami memadukan teknik tradisional dengan sentuhan modern untuk menciptakan busana yang tidak hanya indah dipandang, tetapi juga nyaman dikenakan.</p>
          <ul class="features-list">
            <li>✓ Pengukuran Presisi</li>
            <li>✓ Bahan Premium</li>
            <li>✓ Fitting Sempurna</li>
          </ul>
        </div>
        <div class="intro-stats">
          <div class="stat-item">
            <span class="stat-number">500+</span>
            <span class="stat-label">Busana Dibuat</span>
          </div>
          <div class="stat-item">
            <span class="stat-number">98%</span>
            <span class="stat-label">Pelanggan Puas</span>
          </div>
          <div class="stat-item">
            <span class="stat-number">10+</span>
            <span class="stat-label">Tahun Pengalaman</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Gallery Carousel -->
    <section class="featured-gallery section-padding bg-light">
      <div class="container">
        <div class="section-title">
          <h2>Karya Pilihan</h2>
          <p>Intip beberapa hasil karya terbaik kami</p>
        </div>
        
        <div class="carousel-wrapper">
          <button class="nav-btn prev" @click="scroll('left')">&lt;</button>
          
          <div class="gallery-carousel" ref="scrollContainer">
            <div v-for="item in galleryItems" :key="item.uniqueKey" class="gallery-card carousel-item">
              <div class="gallery-img-wrapper">
                <img :src="item.image" :alt="item.title" loading="lazy" />
                <div class="gallery-overlay">
                  <span class="gallery-cat">{{ item.category }}</span>
                  <h3>{{ item.title }}</h3>
                </div>
              </div>
            </div>
          </div>
          
          <button class="nav-btn next" @click="scroll('right')">&gt;</button>
        </div>
        
        <div class="text-center mt-4">
          <NuxtLink to="/gallery" class="btn btn-outline">Lihat Semua Karya</NuxtLink>
        </div>
      </div>
    </section>

    <!-- Call to Action -->
    <section class="cta-banner">
      <div class="container cta-content">
        <h2>Siap Tampil Memukau?</h2>
        <p>Hubungi kami untuk konsultasi desain dan pengukuran. Slot terbatas setiap bulannya.</p>
        <NuxtLink to="/contact" class="btn btn-primary btn-lg">Hubungi Kami via WhatsApp</NuxtLink>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials section-padding">
      <div class="container">
        <div class="section-title">
          <h2>Kata Mereka</h2>
          <p>Apa kata pelanggan setia kami</p>
        </div>
        <div class="testimonials-grid">
          <div v-for="t in testimonials" :key="t.id" class="testimonial-card">
            <div class="quote-icon">❝</div>
            <p class="testimonial-text">{{ t.text }}</p>
            <div class="testimonial-author">
              <h4>{{ t.name }}</h4>
              <span>{{ t.role }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* Hero */
.hero {
  position: relative;
  height: 90vh;
  min-height: 600px;
  background-image: url('/images/hero-bg.png');
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: center;
  color: white;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.4); /* Dark overlay */
  background: linear-gradient(to right, rgba(26, 26, 46, 0.9), rgba(26, 26, 46, 0.4));
}

.hero-content {
  position: relative;
  z-index: 2;
  width: 100%;
}

.hero-subtitle {
  text-transform: uppercase;
  letter-spacing: 3px;
  font-size: 0.9rem;
  color: var(--color-secondary);
  display: block;
  margin-bottom: 1rem;
}

.hero-title {
  font-size: 4rem;
  font-weight: 700;
  margin-bottom: 1.5rem;
  color: white;
}

.hero-desc {
  font-size: 1.2rem;
  max-width: 600px;
  margin-bottom: 2.5rem;
  opacity: 0.9;
}

.hero-cta {
  display: flex;
  gap: 1rem;
}

.btn-outline-light {
  border: 1px solid white;
  color: white;
  padding: 0.8rem 2rem;
  border-radius: 4px;
  font-weight: 500;
}
.btn-outline-light:hover {
  background: white;
  color: var(--color-primary);
}

/* Intro */
.section-padding {
  padding: 6rem 0;
}

.intro-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.intro-text h2 {
  font-size: 2.5rem;
  margin-bottom: 1.5rem;
}

.features-list {
  margin-top: 2rem;
}
.features-list li {
  margin-bottom: 0.8rem;
  font-size: 1.1rem;
}

.intro-stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

.stat-item {
  background: white;
  padding: 2rem;
  box-shadow: 0 10px 30px rgba(0,0,0,0.05);
  border-radius: 8px;
  text-align: center;
}

.stat-number {
  display: block;
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--color-secondary);
  font-family: var(--font-heading);
}

.stat-label {
  font-size: 0.9rem;
  color: #666;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* Gallery */
.bg-light {
  background-color: var(--color-light-gray);
}
 /* Carousel Styles */
.carousel-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  gap: 1rem;
}

.gallery-carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  gap: 2rem;
  padding-bottom: 1rem; /* hide scrollbar spacing if needed */
  scrollbar-width: none; /* Firefox */
  -ms-overflow-style: none; /* IE/Edge */
  scroll-behavior: smooth;
  width: 100%;
}

.gallery-carousel::-webkit-scrollbar {
  display: none;
}

.carousel-item {
  flex: 0 0 300px;
  scroll-snap-align: center;
}

.nav-btn {
  background: white;
  border: 1px solid #ddd;
  border-radius: 50%;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  font-size: 1.2rem;
  transition: all 0.3s ease;
  z-index: 10;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

.nav-btn:hover {
  background: var(--color-primary);
  color: white;
  border-color: var(--color-primary);
}

/* Original Gallery Card Adjustment for Carousel */
.gallery-card {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  aspect-ratio: 3/4;
}

.gallery-img-wrapper {
  width: 100%;
  height: 100%;
}

.gallery-img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.gallery-card:hover img {
  transform: scale(1.05);
}

.gallery-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
  padding: 2rem 1.5rem 1.5rem;
  color: white;
  transform: translateY(20px);
  opacity: 0;
  transition: all 0.3s ease;
}

.gallery-card:hover .gallery-overlay {
  transform: translateY(0);
  opacity: 1;
}

.gallery-cat {
  font-size: 0.8rem;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--color-secondary);
}

.text-center { text-align: center; }
.mt-4 { margin-top: 2rem; }

/* CTA Banner */
.cta-banner {
  background-color: var(--color-primary);
  color: white;
  padding: 5rem 0;
  text-align: center;
}
.cta-content h2 {
  color: white;
  margin-bottom: 1rem;
}
.cta-content p {
  opacity: 0.8;
  margin-bottom: 2rem;
  font-size: 1.2rem;
}

/* Testimonials */
.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.testimonial-card {
  background: white;
  padding: 2.5rem;
  border-radius: 8px;
  border: 1px solid #eee;
  position: relative;
}

.quote-icon {
  font-size: 3rem;
  color: var(--color-secondary);
  opacity: 0.3;
  line-height: 1;
  margin-bottom: 1rem;
}

.testimonial-text {
  font-style: italic;
  margin-bottom: 1.5rem;
  color: #555;
}

.testimonial-author h4 {
  font-size: 1.1rem;
  margin-bottom: 0.2rem;
}

.testimonial-author span {
  font-size: 0.85rem;
  color: #888;
}

/* Responsive */
@media (max-width: 768px) {
  .hero-title { font-size: 2.5rem; }
  .intro-grid { grid-template-columns: 1fr; gap: 2rem; }
  .section-padding { padding: 4rem 0; }
  .intro-stats { gap: 1rem; }
}
</style>
