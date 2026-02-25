<template>
  <section id="contact" class="section contact-section">
    <div class="container">
      <h2 class="section-title">Get In <span class="highlight">Touch</span></h2>
      <p class="section-subtitle">Always open to new opportunities &amp; collaborations</p>

      <div class="contact-layout">
        <div class="contact-details">
          <a href="mailto:lindambayagi@gmail.com" class="detail-row">
            <i class="fas fa-envelope"></i>
            <span>lindambayagi@gmail.com</span>
          </a>
          <a href="tel:+254796513911" class="detail-row">
            <i class="fas fa-phone-alt"></i>
            <span>+254 796 513 911</span>
          </a>
          <a href="https://linkedin.com/in/linda-buhasio-42626111a" target="_blank" class="detail-row">
            <i class="fab fa-linkedin-in"></i>
            <span>linkedin.com/in/linda-buhasio</span>
          </a>
          <div class="detail-row">
            <i class="fas fa-map-marker-alt"></i>
            <span>Nairobi, Kenya</span>
          </div>
        </div>

        <form class="contact-form" @submit.prevent="handleSubmit">
          <div class="form-row">
            <input type="text" v-model="form.name" placeholder="Name" required />
            <input type="email" v-model="form.email" placeholder="Email" required />
          </div>
          <input type="text" v-model="form.subject" placeholder="Subject" />
          <textarea v-model="form.message" rows="4" placeholder="Your message..." required></textarea>
          <button type="submit" class="send-btn" :class="{ sent: submitted }">
            {{ submitted ? 'Sent!' : 'Send Message' }}
          </button>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const form = reactive({ name: '', email: '', subject: '', message: '' })
const submitted = ref(false)

const handleSubmit = () => {
  const mailtoLink = `mailto:lindambayagi@gmail.com?subject=${encodeURIComponent(form.subject || 'Portfolio Contact')}&body=${encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\n\n${form.message}`)}`
  window.open(mailtoLink, '_blank')
  submitted.value = true
  setTimeout(() => {
    submitted.value = false
    Object.assign(form, { name: '', email: '', subject: '', message: '' })
  }, 3000)
}
</script>

<style scoped>
.contact-section {
  background: var(--color-bg);
}

.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1.4fr;
  gap: 52px;
  max-width: 800px;
  margin: 0 auto;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding-top: 4px;
}

.detail-row {
  display: flex;
  align-items: center;
  gap: 14px;
  font-size: 0.86rem;
  color: var(--color-text-light);
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  transition: var(--transition);
}

.detail-row:hover {
  background: var(--color-bg-alt);
  color: var(--color-text);
}

.detail-row i {
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-xs);
  background: var(--color-primary-light);
  color: var(--color-primary);
  font-size: 0.78rem;
  flex-shrink: 0;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  padding: 11px 16px;
  border: 1.5px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-family: var(--font-sans);
  font-size: 0.86rem;
  color: var(--color-text);
  background: var(--color-bg-card);
  transition: var(--transition);
  outline: none;
}

.contact-form input::placeholder,
.contact-form textarea::placeholder {
  color: var(--color-text-muted);
}

.contact-form input:focus,
.contact-form textarea:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px var(--color-primary-light);
}

.contact-form textarea {
  resize: vertical;
  min-height: 100px;
}

.send-btn {
  align-self: flex-start;
  padding: 11px 28px;
  border: none;
  border-radius: var(--radius-sm);
  background: var(--color-primary);
  color: white;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: var(--transition);
  font-family: var(--font-sans);
  letter-spacing: 0.01em;
}

.send-btn:hover {
  background: var(--color-primary-dark);
  transform: translateY(-1px);
  box-shadow: 0 4px 16px rgba(99, 102, 241, 0.25);
}

.send-btn.sent {
  background: var(--color-success);
}

@media (max-width: 768px) {
  .contact-layout {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .form-row {
    grid-template-columns: 1fr;
  }
}
</style>
