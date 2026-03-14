<template>
  <div class="wellness-container">
    <div class="glass-card main-form">
      <div class="header">
        <div class="icon-circle">🌟</div>
        <h2>AI Wellness Advisor</h2>
        <p>Your safe space for mental reflection</p>
      </div>

      <div class="input-group">
        <label>Your Name</label>
        <input v-model="name" placeholder="How should I address you?" class="custom-input" />
        
        <label>Current Mood</label>
        <textarea v-model="mood" placeholder="What's on your mind today?" class="custom-textarea"></textarea>
      </div>

      <button @click="submitMood" class="submit-btn" :disabled="loading">
        <span v-if="!loading">Submit Reflection</span>
        <span v-else class="loader"></span>
      </button>

      <transition name="slide-up">
        <div v-if="aiMessage" class="ai-insight">
          <div class="insight-badge">✨ AI Guidance</div>
          <p class="insight-text">{{ aiMessage }}</p>
        </div>
      </transition>
    </div>

    <div v-if="history.length > 0" class="history-section">
      <h3>📜 Recent History</h3>
      <div class="history-grid">
        <div v-for="entry in history" :key="entry.id" class="history-card">
          <div class="history-header">
            <strong>{{ entry.full_name }}</strong>
            <span class="time">{{ formatDate(entry.created_at) }}</span>
          </div>
          <p class="user-mood">"{{ entry.mood_text }}"</p>
          <p class="ai-history-resp">AI: {{ entry.ai_message }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import api from '../services/api';

export default {
  data() {
    return {
      name: '',
      mood: '',
      aiMessage: '',
      loading: false,
      history: []
    };
  },
  methods: {
    async submitMood() {
      if (!this.name || !this.mood) {
        alert("Please provide your name and how you feel.");
        return;
      }
      
      this.loading = true;
      try {
        const res = await api.post('/api/moods', {
          full_name: this.name,
          mood_text: this.mood
        });
        this.aiMessage = res.data.ai_message;
        this.fetchHistory(); // Refresh the list
        this.mood = ''; // Clear input
      } catch (err) {
        console.error("API Error:", err);
        alert("Server error. Make sure your backend is running!");
      } finally {
        this.loading = false;
      }
    },
    async fetchHistory() {
      try {
        const res = await api.get('/api/moods');
        this.history = res.data;
      } catch (err) {
        console.error("Fetch Error:", err);
      }
    },
    formatDate(dateString) {
      return new Date(dateString).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
    }
  },
  mounted() {
    this.fetchHistory();
  }
};
</script>

<style scoped>
.wellness-container {
  min-height: 100vh;
  padding: 40px 20px;
  background: radial-gradient(circle at top left, #fdfcfb 0%, #e2d1c3 100%);
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: 'Poppins', sans-serif;
}

.glass-card {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(12px);
  border-radius: 30px;
  padding: 40px;
  width: 100%;
  max-width: 480px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.1);
}

.header { text-align: center; margin-bottom: 30px; }
.icon-circle { 
  font-size: 2rem; background: #fff; width: 60px; height: 60px; 
  line-height: 60px; border-radius: 50%; margin: 0 auto;
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
}

.input-group label { display: block; margin-bottom: 8px; font-weight: 600; color: #555; font-size: 0.9rem; }
.custom-input, .custom-textarea {
  width: 100%; padding: 15px; margin-bottom: 20px; border: 1px solid #eee;
  border-radius: 15px; background: #f9f9f9; box-sizing: border-box;
}

.submit-btn {
  width: 100%; padding: 18px; border-radius: 15px; border: none;
  background: #1a1a1a; color: white; font-weight: bold; cursor: pointer;
  transition: all 0.3s ease;
}

.submit-btn:hover { background: #333; transform: scale(1.02); }

.ai-insight {
  margin-top: 30px; padding: 20px; background: #f0fff4;
  border-radius: 20px; border: 1px solid #c6f6d5;
}

.insight-badge { color: #38a169; font-weight: bold; font-size: 0.75rem; margin-bottom: 10px; }
.insight-text { color: #2d3748; line-height: 1.6; margin: 0; }

.history-section { width: 100%; max-width: 900px; margin-top: 60px; }
.history-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px; }
.history-card { 
  background: #fff; padding: 20px; border-radius: 20px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.02);
}
</style>