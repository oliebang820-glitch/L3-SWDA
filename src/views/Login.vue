<template>
<div class="login-page">
  <!-- Page Header -->
  <section class="page-header">
    <div class="header-content">
      <h1>Student Portal</h1>
      <p>Access Your Academic Information</p>
    </div>
  </section>

  <!-- Login Container -->
  <section class="login-container">
    <div class="login-grid">
      <!-- Login Form -->
      <div class="login-form-section">
        <div class="form-card">
          <div class="portal-icon">
            <span>🎓</span>
          </div>
          <h2>Student Login</h2>
          <p class="form-subtitle">Enter your credentials to access the student portal</p>
          
          <form class="login-form" @submit.prevent="handleLogin">
            <div class="form-group">
              <label for="student-id">Student ID / Email</label>
              <div class="input-wrapper">
                <span class="input-icon">👤</span>
                <input 
                  type="text" 
                  id="student-id" 
                  v-model="credentials.studentId" 
                  placeholder="Enter your student ID or email"
                  required
                />
              </div>
            </div>
            
            <div class="form-group">
              <label for="password">Password</label>
              <div class="input-wrapper">
                <span class="input-icon">🔒</span>
                <input 
                  :type="showPassword ? 'text' : 'password'" 
                  id="password" 
                  v-model="credentials.password" 
                  placeholder="Enter your password"
                  required
                />
                <button type="button" class="toggle-password" @click="togglePassword">
                  {{ showPassword ? '👁️' : '👁️‍🗨️' }}
                </button>
              </div>
            </div>
            
            <div class="form-options">
              <label class="remember-me">
                <input type="checkbox" v-model="rememberMe" />
                <span>Remember me</span>
              </label>
              <a href="#" class="forgot-password">Forgot password?</a>
            </div>
            
            <button type="submit" class="login-btn" :disabled="isLoading">
              <span v-if="!isLoading">Login to Portal</span>
              <span v-else>Logging in...</span>
            </button>
          </form>
          
          <div class="login-help">
            <p>Need help logging in?</p>
            <ul>
              <li>📧 Contact: itsupport@uok.ac.rw</li>
              <li>📞 Phone: +250 788 123 456</li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Portal Information -->
      <div class="portal-info-section">
        <h2>Student Portal</h2>
        <p class="info-subtitle">Access all your academic information in one place</p>
        
        <div class="features-list">
          <div class="feature-item">
            <div class="feature-icon">📚</div>
            <div class="feature-content">
              <h3>Academic Records</h3>
              <p>View your grades, transcripts, and academic history</p>
            </div>
          </div>
          
          <div class="feature-item">
            <div class="feature-icon">📅</div>
            <div class="feature-content">
              <h3>Course Registration</h3>
              <p>Register for courses and manage your schedule</p>
            </div>
          </div>
          
          <div class="feature-item">
            <div class="feature-icon">💳</div>
            <div class="feature-content">
              <h3>Fee Payment</h3>
              <p>View bills and make payments online</p>
            </div>
          </div>
          
          <div class="feature-item">
            <div class="feature-icon">🏠</div>
            <div class="feature-content">
              <h3>Hostel Application</h3>
              <p>Apply for on-campus accommodation</p>
            </div>
          </div>
          
          <div class="feature-item">
            <div class="feature-icon">🎓</div>
            <div class="feature-content">
              <h3>Graduation</h3>
              <p>Apply for graduation and view ceremony details</p>
            </div>
          </div>
          
          <div class="feature-item">
            <div class="feature-icon">📝</div>
            <div class="feature-content">
              <h3>Certificates</h3>
              <p>Request official transcripts and certificates</p>
            </div>
          </div>
        </div>
        
        <!-- New Student Info -->
        <div class="new-student-section">
          <h3>New Student?</h3>
          <p>Visit the admissions office to get your student account credentials.</p>
          <router-link to="/contact" class="btn-contact">Contact Admissions</router-link>
        </div>
      </div>
    </div>
  </section>
</div>
</template>

<script>
export default {
  name: 'LoginSection',
  data() {
    return {
      credentials: {
        studentId: '',
        password: ''
      },
      showPassword: false,
      rememberMe: false,
      isLoading: false
    }
  },
  methods: {
    togglePassword() {
      this.showPassword = !this.showPassword
    },
    handleLogin() {
      this.isLoading = true
      
      // Simulate login
      setTimeout(() => {
        console.log('Login attempt:', this.credentials)
        this.isLoading = false
        
        // Show feedback (in real app, would redirect)
        alert('Login feature coming soon! This is a demo.')
      }, 1500)
    }
  }
}
</script>

<style scoped>
.login-page {
  margin: 0;
  padding: 0;
}

/* Page Header */
.page-header {
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  padding: 4rem 2rem;
  text-align: center;
  color: white;
}

.header-content h1 {
  font-size: 2.5rem;
  margin: 0 0 0.5rem;
  color: white;
}

.header-content p {
  font-size: 1.2rem;
  margin: 0;
  opacity: 0.9;
}

/* Login Container */
.login-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 4rem 2rem;
}

.login-grid {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 4rem;
  align-items: start;
}

/* Login Form Section */
.form-card {
  background: white;
  padding: 3rem;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  text-align: center;
}

.portal-icon {
  width: 80px;
  height: 80px;
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  border-radius: 50%;
  margin: 0 auto 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.portal-icon span {
  font-size: 2.5rem;
}

.form-card h2 {
  font-size: 1.8rem;
  color: #1a5f2a;
  margin: 0 0 0.5rem;
}

.form-subtitle {
  color: #666;
  margin: 0 0 2rem;
}

.login-form {
  text-align: left;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  color: #333;
  font-weight: 500;
  margin-bottom: 0.5rem;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-icon {
  position: absolute;
  left: 1rem;
  font-size: 1.2rem;
  z-index: 1;
}

.input-wrapper input {
  width: 100%;
  padding: 0.75rem 1rem 0.75rem 3rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.input-wrapper input:focus {
  outline: none;
  border-color: #1a5f2a;
}

.toggle-password {
  position: absolute;
  right: 0.75rem;
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
  padding: 0.25rem;
}

.form-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.remember-me {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #555;
  cursor: pointer;
}

.remember-me input {
  width: auto;
}

.forgot-password {
  color: #1a5f2a;
  text-decoration: none;
  font-size: 0.9rem;
}

.forgot-password:hover {
  text-decoration: underline;
}

.login-btn {
  width: 100%;
  padding: 1rem;
  background: #1a5f2a;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease;
}

.login-btn:hover:not(:disabled) {
  background: #2d7a3e;
}

.login-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.login-help {
  margin-top: 2rem;
  padding-top: 2rem;
  border-top: 1px solid #eee;
  text-align: center;
}

.login-help p {
  color: #666;
  margin: 0 0 0.75rem;
}

.login-help ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.login-help ul li {
  color: #555;
  font-size: 0.9rem;
  margin-bottom: 0.5rem;
}

/* Portal Info Section */
.portal-info-section h2 {
  font-size: 2rem;
  color: #1a5f2a;
  margin: 0 0 0.5rem;
}

.info-subtitle {
  color: #666;
  font-size: 1.1rem;
  margin: 0 0 2rem;
}

.features-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.feature-item {
  background: #f8f9fa;
  padding: 1.5rem;
  border-radius: 8px;
  display: flex;
  gap: 1rem;
  transition: transform 0.3s ease;
}

.feature-item:hover {
  transform: translateY(-3px);
}

.feature-icon {
  font-size: 1.8rem;
}

.feature-content h3 {
  color: #1a5f2a;
  font-size: 1.1rem;
  margin: 0 0 0.5rem;
}

.feature-content p {
  color: #666;
  font-size: 0.9rem;
  margin: 0;
  line-height: 1.5;
}

.new-student-section {
  background: #fff9e6;
  padding: 2rem;
  border-radius: 8px;
  border-left: 4px solid #ffd700;
}

.new-student-section h3 {
  color: #1a5f2a;
  font-size: 1.3rem;
  margin: 0 0 0.75rem;
}

.new-student-section p {
  color: #666;
  margin: 0 0 1rem;
}

.btn-contact {
  display: inline-block;
  background: #1a5f2a;
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  text-decoration: none;
  font-weight: 500;
  transition: background 0.3s ease;
}

.btn-contact:hover {
  background: #2d7a3e;
}

/* Responsive */
@media (max-width: 900px) {
  .login-grid {
    grid-template-columns: 1fr;
  }
  
  .portal-info-section {
    order: -1;
  }
  
  .features-list {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .header-content h1 {
    font-size: 2rem;
  }
  
  .form-card {
    padding: 2rem;
  }
}
</style>
