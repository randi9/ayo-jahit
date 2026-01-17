<script setup>
import { ref, computed } from 'vue'

// Data
const categories = ['Semua', 'Kemeja', 'Gaun', 'Jas', 'Batik']
const selectedCategory = ref('Semua')

const galleryItems = [
  { 
    id: 7, 
    image: '/images/gamis-model-1.png', 
    category: 'Gaun', 
    title: 'Gamis Modern Two-Tone',
    material: 'Premium Crepe Gradient',
    style: 'Syari Modern'
  },
  { 
    id: 1, 
    image: '/images/gallery-1.png', 
    category: 'Gaun', 
    title: 'Elegant Silk Evening Gown',
    material: 'Premium Silk',
    style: 'Classic Evening'
  },
  { 
    id: 2, 
    image: '/images/gallery-2.png', 
    category: 'Jas', 
    title: 'Bespoke Charcoal Suit',
    material: 'Italian Wool 120s',
    style: 'Modern Fit'
  },
  { 
    id: 3, 
    image: '/images/gallery-3.png', 
    category: 'Batik', 
    title: 'Modern Geometric Batik',
    material: 'Cotton Primisima',
    style: 'Casual Chic'
  },
  { 
    id: 4, 
    image: '/images/gallery-1.png', 
    category: 'Gaun', 
    title: 'Summer Floral Dress',
    material: 'Chiffon',
    style: 'Summer Breeze'
  },
  { 
    id: 5, 
    image: '/images/gallery-2.png', 
    category: 'Kemeja', 
    title: 'Formal White Shirt',
    material: 'Egyptian Cotton',
    style: 'Slim Fit'
  },
   { 
    id: 6, 
    image: '/images/gallery-3.png', 
    category: 'Batik', 
    title: 'Couple Batik Sarimbit',
    material: 'Silk Batik',
    style: 'Formal Traditional'
  }
]

// Filtering
const filteredItems = computed(() => {
  if (selectedCategory.value === 'Semua') {
    return galleryItems
  }
  return galleryItems.filter(item => item.category === selectedCategory.value)
})

// Lightbox
const isLightboxOpen = ref(false)
const activeItem = ref(null)

const openLightbox = (item) => {
  activeItem.value = item
  isLightboxOpen.value = true
  document.body.style.overflow = 'hidden'
}

const closeLightbox = () => {
  isLightboxOpen.value = false
  activeItem.value = null
  document.body.style.overflow = 'auto'
}
</script>

<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container">
        <h1>Galeri Karya</h1>
        <p>Kumpulan masterpiece yang telah kami ciptakan untuk klien istimewa</p>
      </div>
    </div>

    <div class="container section-padding">
      <!-- Filters -->
      <div class="filters">
        <button 
          v-for="cat in categories" 
          :key="cat"
          @click="selectedCategory = cat"
          :class="['filter-btn', { active: selectedCategory === cat }]"
        >
          {{ cat }}
        </button>
      </div>

      <!-- Grid -->
      <div class="gallery-grid">
        <div 
          v-for="item in filteredItems" 
          :key="item.id" 
          class="gallery-item"
          @click="openLightbox(item)"
        >
          <div class="img-wrapper">
            <img :src="item.image" :alt="item.title" loading="lazy">
            <div class="overlay">
              <span class="view-icon">+</span>
            </div>
          </div>
          <div class="item-info-mini">
            <h3>{{ item.title }}</h3>
            <span>{{ item.category }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Lightbox Modal -->
    <div v-if="isLightboxOpen" class="lightbox" @click="closeLightbox">
      <div class="lightbox-content" @click.stop>
        <button class="close-btn" @click="closeLightbox">&times;</button>
        <div class="lightbox-grid">
          <div class="lightbox-img">
            <img :src="activeItem.image" :alt="activeItem.title">
          </div>
          <div class="lightbox-details">
            <span class="category-tag">{{ activeItem.category }}</span>
            <h2>{{ activeItem.title }}</h2>
            
            <div class="detail-row">
              <span class="label">Bahan</span>
              <span class="value">{{ activeItem.material }}</span>
            </div>
            <div class="detail-row">
              <span class="label">Style</span>
              <span class="value">{{ activeItem.style }}</span>
            </div>
            
            <p class="desc">Dibuat dengan ketelitian tinggi menyesuaikan bentuk tubuh klien. Jahitan rapi dan finishing premium.</p>
            
            <NuxtLink to="/contact" class="btn btn-primary btn-block">Pesan Model Ini</NuxtLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-header {
  background-color: var(--color-primary);
  color: white;
  padding: 8rem 0 4rem;
  text-align: center;
}

.page-header h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: white;
}

.page-header p {
  opacity: 0.8;
  font-size: 1.2rem;
}

.section-padding {
  padding: 4rem 1.5rem;
}

/* Filters */
.filters {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 3rem;
  flex-wrap: wrap;
}

.filter-btn {
  background: white;
  border: 1px solid #e1e1e1;
  padding: 0.6rem 1.5rem;
  border-radius: 50px;
  cursor: pointer;
  font-family: var(--font-body);
  transition: all 0.3s ease;
  color: var(--color-text);
}

.filter-btn:hover, .filter-btn.active {
  background: var(--color-primary);
  color: white;
  border-color: var(--color-primary);
}

/* Grid */
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
}

.gallery-item {
  cursor: pointer;
}

.img-wrapper {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
  aspect-ratio: 3/4;
  margin-bottom: 1rem;
}

.img-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.gallery-item:hover img {
  transform: scale(1.05);
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0,0,0,0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.gallery-item:hover .overlay {
  opacity: 1;
}

.view-icon {
  color: white;
  font-size: 3rem;
  font-weight: 300;
}

.item-info-mini h3 {
  font-size: 1.1rem;
  color: var(--color-primary);
}

.item-info-mini span {
  font-size: 0.9rem;
  color: #888;
}

/* Lightbox */
.lightbox {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.9);
  z-index: 2000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.lightbox-content {
  background: white;
  max-width: 900px;
  width: 100%;
  border-radius: 8px;
  position: relative;
  overflow: hidden;
}

.close-btn {
  position: absolute;
  top: 1rem;
  right: 1.5rem;
  font-size: 2rem;
  background: none;
  border: none;
  cursor: pointer;
  z-index: 10;
  color: #333;
}

.lightbox-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
}

.lightbox-img {
  height: 500px;
}

.lightbox-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.lightbox-details {
  padding: 3rem 2rem;
}

.category-tag {
  text-transform: uppercase;
  font-size: 0.8rem;
  color: var(--color-secondary);
  letter-spacing: 1px;
  display: block;
  margin-bottom: 0.5rem;
}

.lightbox-details h2 {
  font-size: 2rem;
  margin-bottom: 2rem;
}

.detail-row {
  display: flex;
  justify-content: space-between;
  border-bottom: 1px solid #eee;
  padding: 1rem 0;
}

.detail-row .label {
  font-weight: 500;
  color: #333;
}

.detail-row .value {
  color: #666;
}

.desc {
  margin: 2rem 0;
  color: #555;
  line-height: 1.6;
}

.btn-block {
  display: block;
  width: 100%;
  text-align: center;
}

@media (max-width: 768px) {
  .lightbox-grid {
    grid-template-columns: 1fr;
  }
  .lightbox-img {
    height: 300px;
  }
  .lightbox-details {
    padding: 1.5rem;
  }
}
</style>
