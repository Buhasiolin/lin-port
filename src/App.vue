<template>
  <div id="portfolio">
    <HeroSection />
    <ExperienceSection />
    <SkillsSection />
    <EducationSection />
    <ContactSection />
    <FooterSection />
    <ScrollToTop />
  </div>
</template>

<script setup>
import HeroSection from './components/HeroSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import EducationSection from './components/EducationSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
import ScrollToTop from './components/ScrollToTop.vue'
</script>

<style>
#portfolio {
  min-height: 100vh;
}
</style>
