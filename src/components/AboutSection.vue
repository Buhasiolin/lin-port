<template>
  <section id="about" class="section about-section">
    <div class="container">
      <h2 class="section-title">About <span class="highlight">Me</span></h2>

      <div class="about-text">
        <p>
          Results-driven <strong>Project Coordinator</strong> with 5+ years spanning 
          ERP implementations, operational excellence, and business development. Currently working 
          remotely with <strong>Nathan Digital (Dubai)</strong>, coordinating cross-functional teams and delivering 
          enterprise solutions valued at $200K–$500K.
        </p>
        <p>
          I manage the full project lifecycle — requirements gathering, sprint planning, testing, 
          deployment, and post-go-live support — while maintaining client satisfaction above 90%.
        </p>
      </div>

      <div class="stat-cards">
        <div class="stat-card">
          <span class="stat-num">5+</span>
          <span class="stat-label">Years Experience</span>
        </div>
        <div class="stat-card">
          <span class="stat-num">15+</span>
          <span class="stat-label">Projects Delivered</span>
        </div>
        <div class="stat-card">
          <span class="stat-num">95%</span>
          <span class="stat-label">On-time Delivery</span>
        </div>
        <div class="stat-card">
          <span class="stat-num">90%+</span>
          <span class="stat-label">Client Satisfaction</span>
        </div>
      </div>

      <div class="about-cards">
        <div class="info-card">
          <div class="card-icon"><i class="fas fa-map-marker-alt"></i></div>
          <div>
            <p class="card-label">Location</p>
            <p class="card-value">Nairobi, Kenya · Remote</p>
          </div>
        </div>
        <div class="info-card">
          <div class="card-icon"><i class="fas fa-language"></i></div>
          <div>
            <p class="card-label">Languages</p>
            <p class="card-value">English, Kiswahili, German (A1)</p>
          </div>
        </div>
        <div class="info-card">
          <div class="card-icon"><i class="fas fa-graduation-cap"></i></div>
          <div>
            <p class="card-label">Education</p>
            <p class="card-value">BS Business Admin — 2nd Upper</p>
          </div>
        </div>
        <div class="info-card">
          <div class="card-icon"><i class="fas fa-certificate"></i></div>
          <div>
            <p class="card-label">Currently Pursuing</p>
            <p class="card-value">SAP Technology (Coursera)</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.about-section {
  background: var(--color-bg-alt);
}

.about-text {
  max-width: 760px;
  margin: 0 auto 40px;
  text-align: center;
}

.about-text p {
  color: var(--color-text-light);
  margin-bottom: 16px;
  font-size: 0.95rem;
  line-height: 1.85;
}

.about-text strong {
  color: var(--color-text);
  font-weight: 600;
}

.highlight {
  color: var(--color-primary);
}

.stat-cards {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  max-width: 800px;
  margin: 0 auto 40px;
}

.stat-card {
  text-align: center;
  padding: 24px 16px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  transition: var(--transition);
}

.stat-card:hover {
  border-color: var(--color-primary);
  box-shadow: var(--shadow-glow);
  transform: translateY(-2px);
}

.stat-num {
  display: block;
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--color-primary);
  margin-bottom: 4px;
}

.stat-label {
  font-size: 0.78rem;
  color: var(--color-text-muted);
  font-weight: 500;
}

.about-cards {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  max-width: 700px;
  margin: 0 auto;
}

.info-card {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 16px 20px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  transition: var(--transition);
}

.info-card:hover {
  border-color: var(--color-primary);
  box-shadow: var(--shadow-sm);
}

.card-icon {
  width: 42px;
  height: 42px;
  background: var(--color-primary-light);
  color: var(--color-primary);
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-sm);
  font-size: 0.9rem;
  flex-shrink: 0;
}

.card-label {
  font-size: 0.72rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--color-text-muted);
  margin-bottom: 2px;
}

.card-value {
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--color-text);
}

@media (max-width: 768px) {
  .stat-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .about-cards {
    grid-template-columns: 1fr;
  }
  .stat-cards {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
