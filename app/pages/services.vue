<script setup>
const services = [
  {
    title: 'Jahit Custom',
    desc: 'Pembuatan busana dari awal sesuai desain dan ukuran Anda. Termasuk konsultasi, pola, jahit, dan fitting.',
    price: 'Mulai Rp 350.000',
    icon: '🧵'
  },
  {
    title: 'Permak / Alteration',
    desc: 'Memperbaiki ukuran (mengecilkan/membesarkan), potong panjang, ganti resleting, dll.',
    price: 'Mulai Rp 25.000',
    icon: '✂️'
  },
  {
    title: 'Seragam',
    desc: 'Pembuatan seragam untuk kantor, komunitas, keluarga, atau pernikahan dalam jumlah banyak.',
    price: 'Harga Khusus',
    icon: '👔'
  },
  {
    title: 'Payet & Bordir',
    desc: 'Penambahan detail payet atau bordir untuk mempercantik busana Anda.',
    price: 'Tergantung Desain',
    icon: '✨'
  }
]
</script>

<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container">
        <h1>Layanan & Harga</h1>
        <p>Solusi lengkap untuk kebutuhan busana Anda</p>
      </div>
    </div>

    <!-- Services Grid -->
    <section class="section-padding">
      <div class="container">
        <div class="services-grid">
          <div v-for="service in services" :key="service.title" class="service-card">
            <div class="service-icon">{{ service.icon }}</div>
            <div class="service-content">
              <h3>{{ service.title }}</h3>
              <p>{{ service.desc }}</p>
              <div class="price-tag">{{ service.price }}</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Pricing Estimate Table -->
    <section class="section-padding bg-light">
      <div class="container">
        <div class="section-title">
          <h2>Estimasi Biaya Jahit</h2>
          <p>Harga jasa (belum termasuk bahan)</p>
        </div>
        
        <div class="price-table-wrapper">
          <table class="price-table">
            <thead>
              <tr>
                <th>Jenis Busana</th>
                <th>Estimasi Harga</th>
                <th>Waktu Pengerjaan</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td>Kemeja / Blouse</td>
                <td>Rp 150.000 - Rp 300.000</td>
                <td>3 - 7 Hari</td>
              </tr>
              <tr>
                <td>Celana / Rok</td>
                <td>Rp 125.000 - Rp 250.000</td>
                <td>3 - 5 Hari</td>
              </tr>
              <tr>
                <td>Gam / Dress Simple</td>
                <td>Rp 250.000 - Rp 450.000</td>
                <td>1 - 2 Minggu</td>
              </tr>
              <tr>
                <td>Setelan Jas (Bahan)</td>
                <td>Rp 1.500.000 - Rp 3.000.000</td>
                <td>2 - 4 Minggu</td>
              </tr>
              <tr>
                <td>Gaun Pesta / Kebaya</td>
                <td>Rp 500.000 - Rp 2.000.000+</td>
                <td>2 - 6 Minggu</td>
              </tr>
            </tbody>
          </table>
          <p class="note">* Harga dapat berubah tergantung tingkat kerumitan model dan jenis bahan.</p>
        </div>
      </div>
    </section>

    <!-- Policy / FAQ -->
    <section class="section-padding">
      <div class="container faq-container">
        <div class="section-title">
          <h2>Informasi Penting</h2>
        </div>
        <div class="faq-grid">
          <div class="faq-item">
            <h4>Bagaimana cara order?</h4>
            <p>Anda bisa datang langsung ke workshop kami atau konsultasi via WhatsApp terlebih dahulu untuk booking jadwal pengukuran.</p>
          </div>
          <div class="faq-item">
            <h4>Apakah menyediakan bahan?</h4>
            <p>Kami memiliki beberapa stok bahan basic. Namun untuk hasil yang paling sesuai selera, kami sarankan Anda membawa bahan sendiri atau kami bisa bantu carikan.</p>
          </div>
          <div class="faq-item">
            <h4>Berapa lama garansi fitting?</h4>
            <p>Kami memberikan garansi perbaikan gratis selama 2 minggu setelah busana diambil, jika ada bagian yang kurang pas.</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.page-header {
  background-color: var(--color-primary);
  color: white;
  padding: 8rem 0 4rem;
  text-align: center;
}
.page-header h1 { font-size: 3rem; margin-bottom: 1rem; color: white;}
.page-header p { opacity: 0.8; font-size: 1.2rem; }

.section-padding { padding: 5rem 0; }
.bg-light { background-color: var(--color-light-gray); }

.services-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
}

.service-card {
  display: flex;
  gap: 1.5rem;
  padding: 2rem;
  border: 1px solid #eee;
  border-radius: 8px;
  background: white;
  transition: box-shadow 0.3s ease;
}

.service-card:hover { box-shadow: 0 10px 30px rgba(0,0,0,0.08); }

.service-icon {
  font-size: 3rem;
  background: #f9f9f9;
  width: 80px;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  flex-shrink: 0;
}

.service-content h3 { margin-bottom: 0.5rem; font-size: 1.3rem; }
.service-content p { color: #666; margin-bottom: 1rem; font-size: 0.95rem; }
.price-tag {
  color: var(--color-primary);
  font-weight: 600;
  font-family: var(--font-heading);
}

/* Table */
.price-table-wrapper {
  max-width: 900px;
  margin: 0 auto;
  background: white;
  padding: 2rem;
  border-radius: 8px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.05);
}

.price-table { width: 100%; border-collapse: collapse; }
.price-table th, .price-table td {
  padding: 1rem;
  text-align: left;
  border-bottom: 1px solid #eee;
}
.price-table th { background: #f9f9f9; color: var(--color-primary); font-family: var(--font-heading); }
.note { font-size: 0.85rem; color: #888; margin-top: 1rem; font-style: italic; }

/* FAQ */
.faq-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}
.faq-item h4 { margin-bottom: 0.8rem; font-size: 1.1rem; }
.faq-item p { color: #666; font-size: 0.95rem; }

@media (max-width: 768px) {
  .services-grid { grid-template-columns: 1fr; }
  .faq-grid { grid-template-columns: 1fr; }
  .price-table th, .price-table td { font-size: 0.9rem; padding: 0.8rem 0.5rem; }
}
</style>
