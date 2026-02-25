<template>
  <section id="hero" class="hero">
    <div class="container hero-grid">
      <!-- Left: Intro -->
      <div class="hero-text fade-in-up">
        <p class="hero-greeting">Hello, I'm</p>
        <h1 class="hero-title">Linda Buhasio</h1>
        <p class="hero-role">Project Coordinator & Operations Specialist</p>
        <p class="hero-desc">
          I drive project success across ERP implementations and digital transformation
          initiatives — 5+ years delivering results on time, within budget, and above expectations.
        </p>
        <div class="hero-actions">
          <a href="#contact" class="btn-primary">
            <i class="fas fa-paper-plane"></i> Get In Touch
          </a>
          <a href="#experience" class="btn-ghost">View My Work</a>
        </div>

        <div class="hero-stats">
          <div class="stat-item">
            <span class="stat-num">5+</span>
            <span class="stat-label">Years</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat-item">
            <span class="stat-num">15+</span>
            <span class="stat-label">Projects</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat-item">
            <span class="stat-num">95%</span>
            <span class="stat-label">On-time</span>
          </div>
          <div class="stat-divider"></div>
          <div class="stat-item">
            <span class="stat-num">90%+</span>
            <span class="stat-label">Satisfaction</span>
          </div>
        </div>
      </div>

      <!-- Right: About card -->
      <div id="about" class="about-card fade-in-up" style="animation-delay: 0.12s">
        <div class="about-label">
          <span class="label-dot"></span>
          About Me
        </div>
        <p class="about-text">
          Results-driven <strong>Project Coordinator</strong> with expertise spanning
          ERP implementations, operational excellence, and business development. Currently
          at <strong>Nathan Digital (Dubai)</strong>, coordinating cross-functional teams
          and delivering enterprise solutions valued at $200K–$500K.
        </p>
        <p class="about-text">
          I manage the full project lifecycle — requirements gathering, sprint planning,
          testing, deployment, and post-go-live support — with 90%+ client satisfaction.
        </p>

        <div class="quick-facts">
          <div class="fact">
            <i class="fas fa-map-marker-alt"></i>
            <span>Nairobi, Kenya · Remote</span>
          </div>
          <div class="fact">
            <i class="fas fa-language"></i>
            <span>English, Kiswahili, German (A1)</span>
          </div>
          <div class="fact">
            <i class="fas fa-graduation-cap"></i>
            <span>BS Business Admin — 2nd Upper</span>
          </div>
          <div class="fact">
            <i class="fas fa-certificate"></i>
            <span>SAP Technology (In Progress)</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style scoped>
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 80px 0 60px;
  background: var(--color-bg);
  position: relative;
}

.hero::after {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 42%;
  height: 100%;
  background: linear-gradient(160deg, transparent 0%, rgba(99, 102, 241, 0.03) 40%, rgba(99, 102, 241, 0.05) 100%);
  pointer-events: none;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 72px;
  align-items: center;
  position: relative;
  z-index: 1;
}

/* === Left === */
.hero-greeting {
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--color-primary);
  margin-bottom: 8px;
  letter-spacing: 0.02em;
}

.hero-title {
  font-size: 3.1rem;
  font-weight: 800;
  color: var(--color-text);
  line-height: 1.08;
  margin-bottom: 12px;
  letter-spacing: -0.03em;
}

.hero-role {
  font-size: 1.05rem;
  font-weight: 500;
  color: var(--color-text-light);
  margin-bottom: 20px;
}

.hero-desc {
  font-size: 0.92rem;
  color: var(--color-text-muted);
  line-height: 1.8;
  max-width: 440px;
  margin-bottom: 32px;
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 48px;
}

.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 26px;
  background: var(--color-primary);
  color: white;
  font-size: 0.85rem;
  font-weight: 600;
  border-radius: var(--radius-sm);
  transition: var(--transition);
  letter-spacing: 0.01em;
}

.btn-primary:hover {
  background: var(--color-primary-dark);
  transform: translateY(-1px);
  box-shadow: 0 6px 20px rgba(99, 102, 241, 0.28);
  color: white;
}

.btn-primary i {
  font-size: 0.78rem;
}

.btn-ghost {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-text-light);
  padding: 12px 4px;
  position: relative;
  letter-spacing: 0.01em;
}

.btn-ghost::after {
  content: '';
  position: absolute;
  bottom: 10px;
  left: 4px;
  right: 4px;
  height: 1px;
  background: var(--color-text-muted);
  transition: var(--transition);
}

.btn-ghost:hover {
  color: var(--color-primary);
}

.btn-ghost:hover::after {
  background: var(--color-primary);
}

/* Stats */
.hero-stats {
  display: flex;
  align-items: center;
  gap: 0;
}

.stat-item {
  text-align: center;
  padding: 0 20px;
}

.stat-item:first-child {
  padding-left: 0;
}

.stat-divider {
  width: 1px;
  height: 32px;
  background: var(--color-border);
  flex-shrink: 0;
}

.stat-num {
  display: block;
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.02em;
}

.stat-label {
  font-size: 0.7rem;
  color: var(--color-text-muted);
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

/* === Right: About card === */
.about-card {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  padding: 36px 32px;
  box-shadow: var(--shadow-sm);
}

.about-label {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--color-primary);
  margin-bottom: 20px;
}

.label-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--color-primary);
}

.about-text {
  font-size: 0.88rem;
  color: var(--color-text-light);
  line-height: 1.75;
  margin-bottom: 12px;
}

.about-text:last-of-type {
  margin-bottom: 24px;
}

.about-text strong {
  color: var(--color-text);
  font-weight: 600;
}

.quick-facts {
  display: grid;
  gap: 10px;
  padding-top: 20px;
  border-top: 1px solid var(--color-border-light);
}

.fact {
  display: flex;
  align-items: center;
  gap: 12px;
  font-size: 0.82rem;
  color: var(--color-text-light);
}

.fact i {
  width: 28px;
  height: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-xs);
  background: var(--color-primary-light);
  color: var(--color-primary);
  font-size: 0.7rem;
  flex-shrink: 0;
}

@media (max-width: 900px) {
  .hero-grid {
    grid-template-columns: 1fr;
    gap: 48px;
  }
  .hero { min-height: auto; padding: 100px 0 60px; }
  .hero-title { font-size: 2.4rem; }
  .hero::after { display: none; }
}

@media (max-width: 480px) {
  .hero-stats { flex-wrap: wrap; gap: 12px; }
  .stat-divider { display: none; }
  .stat-item { padding: 0 12px; }
}
</style>
