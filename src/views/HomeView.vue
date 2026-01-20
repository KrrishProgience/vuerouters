<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

function goContact() {
  router.push('/contact')
}

function goAbout() {
  router.push({ name: 'about' })
}
</script>

<template>
  <main class="page-container">
    <div class="hero">
      <h1>Welcome Home</h1>
      <p class="subtitle">Experience the clean, modern interface we've built for you.</p>
      <div class="cta-group">
        <button @click="goContact" class="primary-btn">Contact Us</button>
        <button @click="goAbout" class="secondary-btn">About (Named Route)</button>
      </div>
    </div>
  </main>
</template>

<style scoped>
.hero {
  text-align: center;
  padding: 4rem 2rem;
  background: white;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

h1 {
  font-size: 3.5rem;
  font-weight: 800;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, #2563eb 0%, #3b82f6 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -0.02em;
}

.subtitle {
  font-size: 1.25rem;
  color: #64748b;
  margin-bottom: 2.5rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.cta-group {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.primary-btn, .secondary-btn {
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  transition: all 0.2s ease;
  cursor: pointer;
}

.primary-btn {
  background: #2563eb;
  color: white;
  border: none;
}

.primary-btn:hover {
  background: #1d4ed8;
  transform: translateY(-2px);
}

.secondary-btn {
  background: transparent;
  color: #2563eb;
  border: 1px solid #2563eb;
}

.secondary-btn:hover {
  background: #eff6ff;
}
</style>
