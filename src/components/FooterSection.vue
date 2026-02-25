<template>
  <footer class="footer">
    <div class="container footer-inner">
      <p class="footer-copy">&copy; {{ year }} Linda Buhasio</p>
      <div class="footer-links">
        <a href="https://linkedin.com/in/linda-buhasio-42626111a" target="_blank" aria-label="LinkedIn">
          <i class="fab fa-linkedin-in"></i>
        </a>
        <a href="mailto:lindambayagi@gmail.com" aria-label="Email">
          <i class="fas fa-envelope"></i>
        </a>
      </div>
    </div>
  </footer>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  background: var(--color-bg-alt);
  padding: 28px 0;
  border-top: 1px solid var(--color-border);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer-copy {
  font-size: 0.8rem;
  color: var(--color-text-muted);
}

.footer-links {
  display: flex;
  gap: 12px;
}

.footer-links a {
  width: 30px;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  color: var(--color-text-muted);
  transition: var(--transition);
  font-size: 0.8rem;
}

.footer-links a:hover {
  color: var(--color-primary);
  background: var(--color-primary-light);
}
</style>
