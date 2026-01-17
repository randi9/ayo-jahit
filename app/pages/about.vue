<script setup>
</script>

<template>
  <div class="page-container">
    <div class="page-header">
      <div class="container">
        <h1>Tentang Kami</h1>
        <p>Mengenal lebih dekat dapur kreatif Ayo Jahit</p>
      </div>
    </div>

    <!-- Story Section -->
    <section class="story-section section-padding">
      <div class="container grid-2">
        <div class="story-img">
          <img src="/images/hero-bg.png" alt="Tailor Workshop" class="rounded-img">
        </div>
        <div class="story-content">
          <span class="subtitle">Cerita Kami</span>
          <h2>Berawal dari Benang & Jarum</h2>
          <p>Ayo Jahit didirikan pada tahun 2015 dengan satu misi sederhana: menghadirkan busana custom berkualitas tinggi yang dapat diakses oleh semua orang. Kami percaya bahwa pakaian bukan sekadar penutup tubuh, melainkan ekspresi diri pemakainya.</p>
          <p>Selama satu dekade terakhir, kami telah melayani ribuan pelanggan, mulai dari busana harian, seragam kantor, hingga gaun pengantin impian. Setiap potongan kain kami perlakukan dengan hormat, dan setiap jahitan kami kerjakan dengan teliti.</p>
        </div>
      </div>
    </section>

    <!-- Why Us -->
    <section class="why-us bg-light section-padding">
      <div class="container">
        <div class="section-title">
          <h2>Mengapa Memilih Kami?</h2>
        </div>
        <div class="features-grid">
          <div class="feature-card">
            <div class="icon">✂️</div>
            <h3>Jahitan Presisi</h3>
            <p>Pengukuran detail memastikan busana "jatuh" sempurna di badan Anda.</p>
          </div>
          <div class="feature-card">
            <div class="icon">💎</div>
            <h3>Material Premium</h3>
            <p>Kami hanya menggunakan bahan berkualitas terbaik atau sesuai pilihan Anda.</p>
          </div>
          <div class="feature-card">
            <div class="icon">⚡</div>
            <h3>Tepat Waktu</h3>
            <p>Kami menghargai waktu Anda. Garansi selesai sesuai tanggal yang disepakati.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Process -->
    <section class="process section-padding">
      <div class="container">
        <div class="section-title">
          <h2>Proses Kerja</h2>
          <p>4 Langkah mudah memiliki busana impian</p>
        </div>
        <div class="timeline">
          <div class="timeline-item">
            <div class="step-number">01</div>
            <h3>Konsultasi</h3>
            <p>Diskusikan model, bahan, dan budget Anda dengan desainer kami.</p>
          </div>
          <div class="timeline-item">
            <div class="step-number">02</div>
            <h3>Pengukuran</h3>
            <p>Ukur badan secara detail di workshop kami atau panduan online.</p>
          </div>
          <div class="timeline-item">
            <div class="step-number">03</div>
            <h3>Produksi & Fitting</h3>
            <p>Proses jahit dimulai. Termasuk 1x fitting untuk memastikan kesesuaian.</p>
          </div>
          <div class="timeline-item">
            <div class="step-number">04</div>
            <h3>Selesai</h3>
            <p>Busana siap diambil atau dikirim ke alamat Anda.</p>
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

.page-header h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
  color: white;
}

.page-header p {
  opacity: 0.8;
  font-size: 1.2rem;
}

.section-padding { padding: 5rem 0; }
.bg-light { background-color: var(--color-light-gray); }

.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.story-img img {
  border-radius: 8px;
  box-shadow: 20px 20px 0 var(--color-secondary);
}

.subtitle {
  color: var(--color-secondary);
  text-transform: uppercase;
  letter-spacing: 2px;
  font-weight: 500;
  margin-bottom: 1rem;
  display: block;
}

.story-content h2 { margin-bottom: 1.5rem; font-size: 2.5rem; }
.story-content p { margin-bottom: 1rem; color: #555; }

/* Features */
.features-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  margin-top: 3rem;
}

.feature-card {
  background: white;
  padding: 2.5rem;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 5px 20px rgba(0,0,0,0.05);
  transition: transform 0.3s ease;
}

.feature-card:hover { transform: translateY(-10px); }
.feature-card .icon { font-size: 3rem; margin-bottom: 1.5rem; }
.feature-card h3 { margin-bottom: 1rem; }
.feature-card p { color: #666; }

/* Timeline */
.timeline {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
  margin-top: 3rem;
}

.timeline-item { position: relative; padding-top: 2rem; }
.timeline-item::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: #e1e1e1;
}

.step-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--color-secondary);
  opacity: 0.3;
  margin-bottom: 0.5rem;
  font-family: var(--font-heading);
}

@media (max-width: 768px) {
  .grid-2 { grid-template-columns: 1fr; }
  .features-grid { grid-template-columns: 1fr; }
  .timeline { grid-template-columns: 1fr; }
  .timeline-item { padding-left: 2rem; padding-top: 0; border-left: 2px solid #e1e1e1; margin-bottom: 2rem; }
  .timeline-item::before { display: none; }
}
</style>
