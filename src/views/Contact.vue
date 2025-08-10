<template>
  <div class="contact-page">
    <div class="contact-container">
      <div class="contact-content">
        <div class="contact-info">
          <h1>Contactez-moi</h1>
          <p>Disponible pour des opportunités de collaboration ou de recrutement</p>
          
          <div class="contact-details">
            <div class="contact-item">
              <i class="fas fa-envelope"></i>
              <a href="mailto:anasorkhis@gmail.com">anasorkhis@gmail.com</a>
            </div>
            
            <div class="contact-item">
              <i class="fas fa-phone"></i>
              <a href="tel:+14387785746">+1 438-778-5746</a>
            </div>
            
            <div class="contact-item">
              <i class="fas fa-map-marker-alt"></i>
              <span>Montréal, QC, Canada</span>
            </div>
            
            <div class="social-links">
              <a href="https://github.com/yourusername" target="_blank" class="social-link">
                <i class="fab fa-github"></i>
              </a>
              <a href="https://www.linkedin.com/in/anas-orkhis-b1364b263/" target="_blank" class="social-link">
                <i class="fab fa-linkedin-in"></i>
              </a>
            </div>
          </div>
        </div>
        
        <div class="contact-form">
          <h2>Envoyez-moi un message</h2>
          <form @submit.prevent="submitForm">
            <div class="form-group">
              <input type="text" v-model="form.name" placeholder="Votre nom" required>
            </div>
            
            <div class="form-group">
              <input type="email" v-model="form.email" placeholder="Votre email" required>
            </div>
            
            <div class="form-group">
              <input type="text" v-model="form.subject" placeholder="Sujet" required>
            </div>
            
            <div class="form-group">
              <textarea v-model="form.message" placeholder="Votre message" rows="5" required></textarea>
            </div>
            
            <button type="submit" :disabled="isSubmitting">
              <span v-if="!isSubmitting">Envoyer le message</span>
              <span v-else>Envoi en cours...</span>
              <i class="fas fa-paper-plane"></i>
            </button>
          </form>
        </div>
      </div>
    </div>
    
    <div v-if="showSuccess" class="success-message">
      <i class="fas fa-check-circle"></i>
      <p>Votre message a été envoyé avec succès !</p>
      <button @click="showSuccess = false" class="close-btn">×</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Contact',
  data() {
    return {
      form: {
        name: '',
        email: '',
        subject: '',
        message: ''
      },
      isSubmitting: false,
      showSuccess: false
    }
  },
  methods: {
    async submitForm() {
      this.isSubmitting = true;
      
      try {
        // Simulate API call
        await new Promise(resolve => setTimeout(resolve, 1000));
        this.showSuccess = true;
        this.resetForm();
        
        setTimeout(() => {
          this.showSuccess = false;
        }, 5000);
        
      } catch (error) {
        console.error('Error:', error);
      } finally {
        this.isSubmitting = false;
      }
    },
    resetForm() {
      this.form = {
        name: '',
        email: '',
        subject: '',
        message: ''
      };
    }
  }
}
</script>

<style scoped>
.contact-page {
  min-height: 100vh;
  width: 100%;
  margin: 0;
  padding: 0;
  background: #f8f9fa;
  overflow-x: hidden;
}

.contact-container {
  width: 100%;
  max-width: 100%;
  margin: 0;
  background: white;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  padding: 80px 0;
}

.contact-content {
  display: flex;
  flex-wrap: wrap;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  padding: 0 20px;
}

.contact-info {
  flex: 1;
  min-width: 300px;
  padding: 50px;
  background: linear-gradient(135deg, #3a86ff, #8338ec);
  color: white;
}

.contact-info h1 {
  font-size: 2.5rem;
  margin-bottom: 15px;
}

.contact-info p {
  opacity: 0.9;
  margin-bottom: 40px;
}

.contact-details {
  margin-top: 40px;
}

.contact-item {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.contact-item i {
  width: 40px;
  height: 40px;
  background: rgba(255,255,255,0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 15px;
}

.contact-item a, .contact-item span {
  color: white;
  text-decoration: none;
  transition: opacity 0.3s;
}

.contact-item a:hover {
  opacity: 0.9;
  text-decoration: underline;
}

.social-links {
  display: flex;
  gap: 15px;
  margin-top: 30px;
}

.social-link {
  color: white;
  font-size: 1.2rem;
  transition: transform 0.3s;
}

.social-link:hover {
  transform: translateY(-3px);
}

.contact-form {
  flex: 1;
  min-width: 300px;
  padding: 50px;
}

.contact-form h2 {
  font-size: 2rem;
  margin-bottom: 30px;
  color: #333;
}

.form-group {
  margin-bottom: 20px;
}

input, textarea {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

input:focus, textarea:focus {
  border-color: #3a86ff;
  outline: none;
  box-shadow: 0 0 0 3px rgba(58, 134, 255, 0.2);
}

textarea {
  min-height: 120px;
  resize: vertical;
}

button {
  background: linear-gradient(45deg, #3a86ff, #8338ec);
  color: white;
  border: none;
  padding: 12px 30px;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 10px;
  transition: all 0.3s;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.success-message {
  position: fixed;
  bottom: 30px;
  right: 30px;
  background: #4caf50;
  color: white;
  padding: 15px 25px;
  border-radius: 8px;
  display: flex;
  align-items: center;
  gap: 10px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from { transform: translateX(100%); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}

.close-btn {
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
  padding: 0 0 0 15px;
}

@media (max-width: 768px) {
  .contact-content {
    padding: 0 15px;
  }
  
  .contact-info, .contact-form {
    padding: 30px 0;
  }
  
  .contact-page {
    padding: 0;
  }
  
  .contact-container {
    padding: 40px 0;
  }
}
</style>
