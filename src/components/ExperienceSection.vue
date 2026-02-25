<template>
  <section id="experience" class="section experience-section">
    <div class="container">
      <h2 class="section-title"><span class="highlight">Experience</span></h2>
      <p class="section-subtitle">5+ years driving project success &amp; operational excellence</p>

      <div class="timeline">
        <div v-for="(job, index) in jobs" :key="index" class="timeline-item">
          <div class="timeline-marker"></div>
          <div class="timeline-content">
            <div class="job-header">
              <div>
                <h3 class="job-title">{{ job.title }}</h3>
                <p class="job-company">{{ job.company }}</p>
              </div>
              <span class="job-date">{{ job.period }}</span>
            </div>
            <ul class="job-list">
              <li v-for="(item, i) in job.highlights" :key="i">{{ item }}</li>
            </ul>
            <div v-if="job.tags" class="job-tags">
              <span v-for="tag in job.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>

      <div class="early-career">
        <h3 class="early-title">Earlier Roles</h3>
        <div class="early-list">
          <div v-for="(role, i) in earlyCareer" :key="i" class="early-item">
            <span class="early-year">{{ role.year }}</span>
            <span class="early-role">{{ role.title }}</span>
            <span class="early-company">{{ role.company }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const jobs = [
  {
    title: 'Project Coordinator',
    company: 'Nathan Digital — Dubai, UAE (Remote)',
    period: 'Apr 2024 – Present',
    highlights: [
      'Coordinate 60% of assigned ERP projects from initiation to go-live, maintaining 95% on-time delivery for projects valued at $200K–$500K.',
      'Lead cross-functional teams of 6+ members across multiple time zones with consistent alignment.',
      'Primary liaison between clients and technical teams, managing 15+ concurrent projects with 90%+ client satisfaction.',
      'Prepare documentation — project plans, RAID logs, change requests — contributing to 25% reduction in project risk.',
      'Enforce QA processes supporting 95% UAT pass rate; deliver training for 100+ end-users.',
    ],
    tags: ['ERP', 'Agile', 'Stakeholder Mgmt', 'QA/UAT'],
  },
  {
    title: 'Project Management & Operations',
    company: 'Acorn Holdings Limited — Nairobi, Kenya',
    period: 'Oct 2022 – Apr 2024',
    highlights: [
      'Coordinated 5+ concurrent improvement projects within scope, timelines, and budget.',
      'Led Q1 Internal Audit across Karen property, identifying 15+ improvement opportunities.',
      'Implemented inventory tracking system reducing asset discrepancies by 35%.',
      'Enhanced processes for Qwetu Student Residencies — 20% increase in tenant satisfaction.',
    ],
    tags: ['Operations', 'Audit', 'Budget Mgmt'],
  },
  {
    title: 'Junior Project Manager',
    company: 'Kune Food Lab. Limited — Nairobi, Kenya',
    period: 'Feb 2022 – Jul 2022',
    highlights: [
      'Managed 3 concurrent projects from initiation to closure with full stakeholder coordination.',
      'Launched 2 tech systems — streamlining processes and improving operational efficiency by 30%.',
      'Built centralized document repository with version control for 20+ team members.',
    ],
    tags: ['Tech Implementation', 'Process Automation'],
  },
  {
    title: 'Business Development Associate',
    company: 'Power Financial Wellness — Nairobi, Kenya',
    period: 'May 2021 – Feb 2022',
    highlights: [
      'Developed 20+ strategic partnerships across East Africa, contributing to 5% business growth.',
      'Led app onboarding for 30+ companies transitioning to mobile platforms.',
      'Managed customer support team, maintaining satisfaction rates above 90%.',
    ],
    tags: ['Partnerships', 'App Onboarding'],
  },
  {
    title: 'Customer Service Representative',
    company: 'Altice USA — Remote',
    period: 'Jun 2020 – Dec 2020',
    highlights: [
      'Provided technical support to 50+ customers daily — 95% first-call resolution rate.',
      'Maintained CRM records for seamless service continuity; strong remote performance.',
    ],
    tags: ['CRM', 'Remote Work'],
  },
]

const earlyCareer = [
  { year: '2020', title: 'Marketing & Sales Rep', company: 'Subway Kenya' },
  { year: '2019', title: 'PM Assistant', company: 'Ministry of Lands & Physical Planning' },
  { year: '2018', title: 'Brand Ambassador', company: 'Air Travel & Related Studies Center' },
]
</script>

<style scoped>
.experience-section {
  background: var(--color-bg-alt);
}

.timeline {
  position: relative;
  padding-left: 28px;
  max-width: 780px;
  margin: 0 auto;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 5px;
  top: 6px;
  bottom: 6px;
  width: 2px;
  background: var(--color-border);
}

.timeline-item {
  position: relative;
  padding-bottom: 28px;
}

.timeline-item:last-child {
  padding-bottom: 0;
}

.timeline-marker {
  position: absolute;
  left: -28px;
  top: 8px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--color-bg-card);
  border: 2.5px solid var(--color-border);
  z-index: 1;
  transition: var(--transition);
}

.timeline-item:first-child .timeline-marker {
  background: var(--color-primary);
  border-color: var(--color-primary);
}

.timeline-item:hover .timeline-marker {
  border-color: var(--color-primary);
}

.timeline-content {
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: 24px 28px;
  transition: var(--transition);
}

.timeline-content:hover {
  border-color: rgba(99, 102, 241, 0.25);
  box-shadow: var(--shadow-md);
}

.job-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 16px;
  margin-bottom: 14px;
}

.job-title {
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.01em;
}

.job-company {
  font-size: 0.82rem;
  color: var(--color-text-muted);
  margin-top: 3px;
}

.job-date {
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--color-primary);
  background: var(--color-primary-light);
  padding: 4px 12px;
  border-radius: 50px;
  white-space: nowrap;
  flex-shrink: 0;
  letter-spacing: 0.01em;
}

.job-list {
  list-style: none;
  display: grid;
  gap: 6px;
  margin-bottom: 16px;
}

.job-list li {
  font-size: 0.84rem;
  color: var(--color-text-light);
  line-height: 1.65;
  padding-left: 14px;
  position: relative;
}

.job-list li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 9px;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: var(--color-text-muted);
}

.job-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.tag {
  font-size: 0.7rem;
  font-weight: 600;
  padding: 3px 10px;
  background: var(--color-bg-alt);
  color: var(--color-text-light);
  border-radius: 50px;
  border: 1px solid var(--color-border);
  letter-spacing: 0.01em;
}

.early-career {
  max-width: 780px;
  margin: 36px auto 0;
  padding: 24px 28px;
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

.early-title {
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--color-text-muted);
  margin-bottom: 14px;
}

.early-list {
  display: grid;
  gap: 8px;
}

.early-item {
  display: flex;
  align-items: baseline;
  gap: 16px;
  font-size: 0.84rem;
}

.early-year {
  font-weight: 700;
  color: var(--color-primary);
  font-size: 0.78rem;
  min-width: 38px;
  font-variant-numeric: tabular-nums;
}

.early-role {
  font-weight: 600;
  color: var(--color-text);
}

.early-company {
  color: var(--color-text-muted);
}

@media (max-width: 600px) {
  .job-header {
    flex-direction: column;
    gap: 6px;
  }
  .timeline {
    padding-left: 22px;
  }
  .timeline-marker {
    left: -22px;
    width: 10px;
    height: 10px;
  }
  .timeline-content {
    padding: 20px;
  }
}
</style>
