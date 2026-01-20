<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="app-wrapper">
    <header class="navbar">
      <div class="container nav-content">
        <div class="logo">Surya Sir</div>
        
        <nav>
          <RouterLink to="/">Home</RouterLink>
          <RouterLink :to="{ name: 'about' }">About</RouterLink>
          <RouterLink to="/contact">Contact</RouterLink>
          <div class="divider"></div>
          <RouterLink to="/user/123">User 1</RouterLink>
          <RouterLink to="/user/456">User 2</RouterLink>
        </nav>
      </div>
    </header>

    <main class="main-content">
      <div class="container">
        <RouterView v-slot="{ Component }">
          <transition name="fade" mode="out-in">
            <component :is="Component" />
          </transition>
        </RouterView>
      </div>
    </main>

    <footer class="footer">
      <div class="container footer-content">
        <p>&copy; 2025 Kalyan Sir. All rights reserved.</p>
        <div class="social-links">
          <span class="muted">Privacy Policy</span>
          <span class="muted">Terms of Service</span>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.app-wrapper {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.navbar {
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid #e2e8f0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.nav-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 4rem;
}

.logo {
  font-size: 1.5rem;
  font-weight: 800;
  color: #1e293b;
  letter-spacing: -0.05em;
}

nav {
  display: flex;
  gap: 2rem;
}

nav a {
  text-decoration: none;
  color: #64748b;
  font-weight: 500;
  font-size: 0.95rem;
  transition: color 0.2s;
}

nav a:hover, nav a.router-link-active {
  color: #2563eb;
}

.divider {
  width: 1px;
  background-color: #e2e8f0;
  margin: 0 0.5rem;
}

.main-content {
  flex: 1;
  padding: 3rem 0;
}

.footer {
  background: #f8fafc;
  border-top: 1px solid #e2e8f0;
  padding: 2rem 0;
  margin-top: auto;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer p {
  color: #64748b;
  font-size: 0.875rem;
}

.social-links {
  display: flex;
  gap: 1.5rem;
}

.muted {
  color: #94a3b8;
  font-size: 0.875rem;
  cursor: pointer;
}

.muted:hover {
  color: #64748b;
}

/* Transitions */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
