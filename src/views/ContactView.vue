<template>
  <div class="page-container">
    <div class="contact-wrapper">
      <div class="contact-info">
        <h1>Get in Touch</h1>
        <p>We'd love to hear from you. Send us a message and we'll respond as soon as possible.</p>
        
        <div class="info-list">
          <div class="info-item">
            <span class="label">Email</span>
            <span class="value">hello@example.com</span>
          </div>
          <div class="info-item">
            <span class="label">Office</span>
            <span class="value">123 Web Dev Lane<br>San Francisco, CA</span>
          </div>
        </div>
      </div>

      <div class="contact-form-card">
        <form @submit.prevent>
          <div class="form-group">
            <label for="name">Name</label>
            <input type="text" id="name" placeholder="Chaitanya" />
          </div>
          
          <div class="form-group">
            <label for="email">Email</label>
            <input type="email" id="email" placeholder="chaitanya@lanka.com" />
          </div>
          
          <div class="form-group">
            <label for="message">Message</label>
            <textarea id="message" rows="4" placeholder="Your message..."></textarea>
          </div>
          
          <button type="submit" class="submit-btn">Send Message</button>
        </form>
      </div>
    </div>
  </div>
</template>

<style scoped>
.contact-wrapper {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  max-width: 1000px;
  margin: 0 auto;
  align-items: start;
}

@media (max-width: 768px) {
  .contact-wrapper {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}

h1 {
  font-size: 2.5rem;
  color: #1e293b;
  margin-bottom: 1rem;
}

.contact-info p {
  color: #64748b;
  margin-bottom: 2rem;
  line-height: 1.6;
}

.info-item {
  margin-bottom: 1.5rem;
}

.label {
  display: block;
  font-weight: 600;
  color: #94a3b8;
  font-size: 0.875rem;
  margin-bottom: 0.25rem;
}

.value {
  color: #334155;
  font-size: 1.125rem;
}

.contact-form-card {
  background: white;
  padding: 2rem;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.form-group {
  margin-bottom: 1.5rem;
}

label {
  display: block;
  margin-bottom: 0.5rem;
  color: #475569;
  font-weight: 500;
}

input, textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-family: inherit;
  transition: border-color 0.2s;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
}

.submit-btn {
  width: 100%;
  padding: 0.875rem;
  background: #2563eb;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.submit-btn:hover {
  background: #1d4ed8;
}
</style>
