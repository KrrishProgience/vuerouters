<template>
  <div class="page-container">
    <div class="content-card">
      <h1>About Us</h1>
      <p class="lead">Building the future of web applications with Vue 3.</p>
      
      <div class="features-grid">
        <div class="feature-item">
          <div class="icon">🚀</div>
          <h3>Fast Performance</h3>
          <p>Powered by Vite for lightning-fast reloading and building.</p>
        </div>
        <div class="feature-item">
          <div class="icon">🎨</div>
          <h3>Modern Design</h3>
          <p>Clean aesthetics focusing on usability and user experience.</p>
        </div>
        <div class="feature-item">
          <div class="icon">🔧</div>
          <h3>Maintainable</h3>
          <p>Structured with Vue components for easy scalability.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.content-card {
  background: white;
  padding: 3rem;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

h1 {
  font-size: 2.5rem;
  color: #1e293b;
  margin-bottom: 1rem;
}

.lead {
  font-size: 1.25rem;
  color: #64748b;
  margin-bottom: 3rem;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.feature-item {
  padding: 1.5rem;
  background: #f8fafc;
  border-radius: 12px;
  transition: transform 0.2s;
}

.feature-item:hover {
  transform: translateY(-5px);
}

.icon {
  font-size: 2rem;
  margin-bottom: 1rem;
}

h3 {
  color: #334155;
  margin-bottom: 0.5rem;
}

p {
  color: #64748b;
  line-height: 1.6;
}
</style>
