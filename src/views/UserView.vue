<script setup>
import { useRoute } from 'vue-router'
import { ref, watch } from 'vue'

const route = useRoute()
const userId = ref(route.params.id)

// Watch for param changes if the user navigates from /user/1 to /user/2
watch(
  () => route.params.id,
  (newId) => {
    userId.value = newId
  }
)
</script>

<template>
  <div class="page-container">
    <div class="profile-card">
      <div class="avatar-placeholder">
        {{ userId.substring(0, 2) }}
      </div>
      <h1>User Profile</h1>
      <div class="info-row">
        <span class="label">User ID:</span>
        <span class="value">{{ userId }}</span>
      </div>
      <p class="description">
        This is a dynamic route example. The content changes based on the URL parameter.
      </p>
    </div>
  </div>
</template>

<style scoped>
.profile-card {
  background: white;
  padding: 3rem;
  border-radius: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
  text-align: center;
  max-width: 500px;
  margin: 0 auto;
}

.avatar-placeholder {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #2563eb, #60a5fa);
  border-radius: 50%;
  margin: 0 auto 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: 700;
  font-size: 1.5rem;
}

h1 {
  margin-bottom: 2rem;
  color: #1e293b;
}

.info-row {
  background: #f1f5f9;
  padding: 1rem;
  border-radius: 8px;
  margin-bottom: 1.5rem;
  display: inline-flex;
  gap: 1rem;
  align-items: center;
}

.label {
  font-weight: 600;
  color: #64748b;
}

.value {
  font-family: monospace;
  font-size: 1.2rem;
  color: #2563eb;
  font-weight: 700;
}

.description {
  color: #94a3b8;
  line-height: 1.6;
}
</style>
