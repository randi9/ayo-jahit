<script setup>
</script>

<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container">
        <h1>Hubungi Kami</h1>
        <p>Konsultasikan kebutuhan jahit Anda sekarang</p>
      </div>
    </div>

    <section class="section-padding">
      <div class="container">
        <div class="contact-grid">
          <!-- Info Column -->
          <div class="contact-info">
            <h2>Informasi Kontak</h2>
            <p class="intro-p">Punya pertanyaan seputar model baju atau ingin reservasi waktu konsultasi? Jangan ragu untuk menghubungi kami.</p>
            
            <div class="info-item">
              <span class="label">Alamat Workshop</span>
              <p>Jl. Jenderal Sudirman No. 123<br>Kota Jakarta Selatan, DKI Jakarta 12190</p>
            </div>
            
            <div class="info-item">
              <span class="label">Telepon / WhatsApp</span>
              <p><a href="tel:+6281234567890">+62 812 3456 7890</a></p>
            </div>
            
            <div class="info-item">
              <span class="label">Email</span>
              <p><a href="mailto:hello@ayojahit.com">hello@ayojahit.com</a></p>
            </div>
            
            <div class="info-item">
              <span class="label">Jam Operasional</span>
              <p>Senin - Jumat: 09.00 - 17.00<br>Sabtu: 09.00 - 15.00<br>Minggu: Tutup (By Appointment Only)</p>
            </div>

            <div class="social-links">
              <a href="#" class="social-btn">Instagram</a>
              <a href="#" class="social-btn">Facebook</a>
            </div>
          </div>

          <!-- Form Column -->
          <div class="contact-form-wrapper">
            <form class="contact-form" @submit.prevent>
              <h3>Kirim Pesan</h3>
              
              <div class="form-group">
                <label for="name">Nama Lengkap</label>
                <input type="text" id="name" placeholder="Nama Anda" class="form-input">
              </div>
              
              <div class="form-group">
                <label for="contact">No. WhatsApp / Email</label>
                <input type="text" id="contact" placeholder="Contoh: 08123..." class="form-input">
              </div>
              
              <div class="form-group">
                <label for="subject">Topik</label>
                <select id="subject" class="form-select">
                  <option>Konsultasi Jahit</option>
                  <option>Tanya Harga</option>
                  <option>Konfirmasi Order</option>
                  <option>Lainnya</option>
                </select>
              </div>
              
              <div class="form-group">
                <label for="message">Pesan Anda</label>
                <textarea id="message" rows="5" placeholder="Tuliskan detail kebutuhan Anda..." class="form-textarea"></textarea>
              </div>
              
              <button type="submit" class="btn btn-primary full-width">Kirim Pesan</button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- Map Placeholder -->
    <section class="map-section">
      <div class="map-placeholder">
        <p>🗺️ Google Maps Placeholder</p>
        <span class="map-note">Peta lokasi workshop akan ditampilkan di sini</span>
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

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
}

.intro-p { color: #666; margin-bottom: 2rem; line-height: 1.6; }

.info-item { margin-bottom: 1.5rem; }
.info-item .label { 
  display: block; 
  font-family: var(--font-heading); 
  font-weight: 700; 
  color: var(--color-primary);
  margin-bottom: 0.3rem; 
}
.info-item p { color: #555; }

.contact-form-wrapper {
  background: white;
  padding: 2.5rem;
  border-radius: 8px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.05);
  border: 1px solid #eee;
}

.contact-form h3 { margin-bottom: 1.5rem; color: var(--color-primary); }

.form-group { margin-bottom: 1.2rem; }
.form-group label { display: block; margin-bottom: 0.5rem; font-size: 0.9rem; font-weight: 500; }

.form-input, .form-select, .form-textarea {
  width: 100%;
  padding: 0.8rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-family: var(--font-body);
  transition: border-color 0.3s ease;
}

.form-input:focus, .form-select:focus, .form-textarea:focus {
  outline: none;
  border-color: var(--color-primary);
}

.full-width { width: 100%; }

.social-links { margin-top: 2rem; display: flex; gap: 1rem; }
.social-btn {
  padding: 0.5rem 1.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 0.9rem;
}

.map-section { height: 400px; background: #f0f0f0; display: flex; align-items: center; justify-content: center; }
.map-placeholder { text-align: center; color: #888; }
.map-note { font-size: 0.9rem; margin-top: 0.5rem; display: block; }

@media (max-width: 768px) {
  .contact-grid { grid-template-columns: 1fr; gap: 3rem; }
}
</style>
