<template>
  <section id="education" class="section education-section">
    <div class="container">
      <h2 class="section-title"><span class="highlight">Education</span></h2>
      <p class="section-subtitle">Academic background &amp; certifications</p>

      <div class="edu-list">
        <div v-for="(edu, index) in education" :key="index" class="edu-row">
          <div class="edu-left">
            <span class="edu-period">{{ edu.period }}</span>
          </div>
          <div class="edu-body">
            <h3 class="edu-degree">{{ edu.degree }}</h3>
            <p class="edu-school">{{ edu.school }}</p>
            <p v-if="edu.detail" class="edu-detail">{{ edu.detail }}</p>
          </div>
          <span v-if="edu.badge" class="edu-badge">{{ edu.badge }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const education = [
  {
    degree: 'SAP Technology Course',
    school: 'Coursera Online',
    period: 'Jun 2025 – Present',
    detail: 'Pursuing SAP certification to deepen ERP expertise.',
    badge: 'In Progress',
  },
  {
    degree: 'BS Business Administration — Project Management',
    school: 'Dedan Kimathi University of Technology, Kenya',
    period: '2016 – 2020',
    detail: 'Graduated with Second Class Upper Division honours.',
    badge: '2nd Upper',
  },
  {
    degree: 'Certificate — Computer Applications',
    school: 'Kenya Institute of Management, Kenya',
    period: '2016',
    detail: null,
    badge: null,
  },
]
</script>

<style scoped>
.education-section {
  background: var(--color-bg-alt);
}

.edu-list {
  max-width: 740px;
  margin: 0 auto;
  display: grid;
  gap: 12px;
}

.edu-row {
  display: flex;
  align-items: baseline;
  gap: 24px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 22px 28px;
  transition: var(--transition);
}

.edu-row:hover {
  border-color: rgba(99, 102, 241, 0.2);
  box-shadow: var(--shadow-md);
}

.edu-left {
  flex-shrink: 0;
  min-width: 120px;
}

.edu-period {
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--color-text-muted);
  font-variant-numeric: tabular-nums;
}

.edu-body {
  flex: 1;
}

.edu-degree {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 2px;
  letter-spacing: -0.01em;
}

.edu-school {
  font-size: 0.82rem;
  color: var(--color-text-light);
}

.edu-detail {
  font-size: 0.78rem;
  color: var(--color-text-muted);
  margin-top: 4px;
}

.edu-badge {
  flex-shrink: 0;
  font-size: 0.7rem;
  font-weight: 700;
  color: var(--color-primary);
  background: var(--color-primary-light);
  padding: 4px 12px;
  border-radius: 50px;
  letter-spacing: 0.01em;
}

@media (max-width: 600px) {
  .edu-row {
    flex-direction: column;
    gap: 4px;
    padding: 18px 20px;
  }

  .edu-left {
    min-width: auto;
  }
}
</style>
