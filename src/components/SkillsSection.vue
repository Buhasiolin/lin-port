<template>
  <section id="skills" class="section skills-section">
    <div class="container">
      <h2 class="section-title"><span class="highlight">Skills</span></h2>
      <p class="section-subtitle">Tools, methodologies &amp; competencies</p>

      <div class="skills-grid">
        <div v-for="(category, index) in categories" :key="index" class="skill-group">
          <h3 class="group-label">{{ category.name }}</h3>
          <div class="skill-list">
            <span v-for="skill in category.skills" :key="skill" class="skill-chip">
              {{ skill }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const categories = [
  {
    name: 'Project Management',
    skills: ['Jira', 'Asana', 'Monday', 'Trello', 'MS Project'],
  },
  {
    name: 'Methodologies',
    skills: ['Agile', 'Scrum', 'Kanban', 'Waterfall', 'Lean Six Sigma', 'SDLC'],
  },
  {
    name: 'Communication',
    skills: ['Slack', 'Microsoft Teams', 'Zoom', 'Google Meet'],
  },
  {
    name: 'Productivity & Cloud',
    skills: ['Office 365', 'Google Workspace', 'SharePoint', 'Confluence', 'OneDrive', 'Dropbox'],
  },
  {
    name: 'CRM & Business',
    skills: ['Salesforce', 'HubSpot', 'Zendesk', 'Microsoft Dynamics'],
  },
  {
    name: 'Core Competencies',
    skills: ['Risk Management', 'Budget Management', 'Quality Assurance', 'Change Management', 'Data Visualization'],
  },
]
</script>

<style scoped>
.skills-section {
  background: var(--color-bg);
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
}

.skill-group {
  padding: 22px 20px;
  border-radius: var(--radius-md);
  background: var(--color-bg-card);
  border: 1px solid var(--color-border);
  transition: var(--transition);
}

.skill-group:hover {
  border-color: rgba(99, 102, 241, 0.2);
  box-shadow: var(--shadow-md);
}

.group-label {
  font-size: 0.68rem;
  font-weight: 700;
  color: var(--color-primary);
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.group-label::before {
  content: '';
  width: 3px;
  height: 12px;
  background: var(--color-primary);
  border-radius: 2px;
  flex-shrink: 0;
}

.skill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.skill-chip {
  font-size: 0.78rem;
  font-weight: 500;
  padding: 5px 12px;
  border-radius: 50px;
  background: var(--color-bg-alt);
  color: var(--color-text-light);
  border: 1px solid transparent;
  transition: var(--transition);
}

.skill-chip:hover {
  background: var(--color-primary-light);
  border-color: rgba(99, 102, 241, 0.15);
  color: var(--color-primary);
}

@media (max-width: 768px) {
  .skills-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>
