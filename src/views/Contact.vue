<template>
<div class="contact-page">
  <!-- Page Header -->
  <section class="page-header">
    <div class="header-content">
      <h1>Contact Us</h1>
      <p>We'd Love to Hear From You</p>
    </div>
  </section>

  <!-- Contact Container -->
  <section class="contact-container">
    <div class="contact-grid">
      <!-- Contact Form -->
      <div class="contact-form-section">
        <h2>Send Us a Message</h2>
        <form class="contact-form" @submit.prevent="submitForm">
          <div class="form-group">
            <label for="name">Full Name</label>
            <input 
              type="text" 
              id="name" 
              v-model="formData.name" 
              placeholder="Enter your full name"
              required
            />
          </div>
          
          <div class="form-group">
            <label for="email">Email Address</label>
            <input 
              type="email" 
              id="email" 
              v-model="formData.email" 
              placeholder="Enter your email address"
              required
            />
          </div>
          
          <div class="form-group">
            <label for="phone">Phone Number</label>
            <input 
              type="tel" 
              id="phone" 
              v-model="formData.phone" 
              placeholder="Enter your phone number"
            />
          </div>
          
          <div class="form-group">
            <label for="subject">Subject</label>
            <select id="subject" v-model="formData.subject" required>
              <option value="">Select a subject</option>
              <option value="admissions">Admissions</option>
              <option value="academics">Academic Programs</option>
              <option value="student-affairs">Student Affairs</option>
              <option value="general">General Inquiry</option>
              <option value="feedback">Feedback</option>
            </select>
          </div>
          
          <div class="form-group">
            <label for="message">Message</label>
            <textarea 
              id="message" 
              v-model="formData.message" 
              placeholder="Enter your message"
              rows="5"
              required
            ></textarea>
          </div>
          
          <button type="submit" class="submit-btn">Send Message</button>
        </form>
        
        <div class="success-message" v-if="submitted">
          <span>✅</span>
          <p>Thank you for your message! We'll get back to you soon.</p>
        </div>
      </div>

      <!-- Contact Information -->
      <div class="contact-info-section">
        <h2>Get in Touch</h2>
        
        <div class="info-card">
          <div class="info-item">
            <div class="info-icon">📍</div>
            <div class="info-content">
              <h3>Address</h3>
              <p>University of Kigali<br/>KG 123 Street<br/>Kigali, Rwanda</p>
            </div>
          </div>
          
          <div class="info-item">
            <div class="info-icon">📞</div>
            <div class="info-content">
              <h3>Phone</h3>
              <p>+250 788 123 456<br/>+250 788 234 567</p>
            </div>
          </div>
          
          <div class="info-item">
            <div class="info-icon">✉️</div>
            <div class="info-content">
              <h3>Email</h3>
              <p>admissions@uok.ac.rw<br/>info@uok.ac.rw</p>
            </div>
          </div>
          
          <div class="info-item">
            <div class="info-icon">🌐</div>
            <div class="info-content">
              <h3>Website</h3>
              <p>www.uok.ac.rw</p>
            </div>
          </div>
        </div>

        <!-- Office Hours -->
        <div class="office-hours">
          <h3>Office Hours</h3>
          <ul>
            <li><span>Monday - Friday</span><span>8:00 AM - 5:00 PM</span></li>
            <li><span>Saturday</span><span>9:00 AM - 1:00 PM</span></li>
            <li><span>Sunday</span><span>Closed</span></li>
          </ul>
        </div>

        <!-- Social Media -->
        <div class="social-media">
          <h3>Follow Us</h3>
          <div class="social-links">
            <a href="#" class="social-link">📘</a>
            <a href="#" class="social-link">🐦</a>
            <a href="#" class="social-link">📸</a>
            <a href="#" class="social-link">▶️</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Map Section -->
  <section class="map-section">
    <div class="map-container">
      <h2>Find Us</h2>
      <div class="map-placeholder">
        <span>🗺️</span>
        <p>University of Kigali Campus Map</p>
        <p class="map-note">Location: KG 123 Street, Kigali, Rwanda</p>
      </div>
    </div>
  </section>
</div>
</template>

<script>
export default {
  name: 'ContactSection',
  data() {
    return {
      formData: {
        name: '',
        email: '',
        phone: '',
        subject: '',
        message: ''
      },
      submitted: false
    }
  },
  methods: {
    submitForm() {
      // Simulate form submission
      console.log('Form submitted:', this.formData)
      this.submitted = true
      
      // Reset form after showing success message
      setTimeout(() => {
        this.formData = {
          name: '',
          email: '',
          phone: '',
          subject: '',
          message: ''
        }
      }, 3000)
    }
  }
}
</script>

<style scoped>
.contact-page {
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

/* Contact Container */
.contact-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 4rem 2rem;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 4rem;
}

/* Form Section */
.contact-form-section h2,
.contact-info-section h2 {
  font-size: 2rem;
  color: #1a5f2a;
  margin: 0 0 2rem;
}

.contact-form {
  background: #f8f9fa;
  padding: 2rem;
  border-radius: 8px;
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

.form-group input,
.form-group select,
.form-group textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
  font-family: inherit;
  transition: border-color 0.3s ease;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #1a5f2a;
}

.form-group textarea {
  resize: vertical;
}

.submit-btn {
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

.submit-btn:hover {
  background: #2d7a3e;
}

.success-message {
  background: #d4edda;
  color: #155724;
  padding: 1.5rem;
  border-radius: 4px;
  text-align: center;
  margin-top: 1.5rem;
}

.success-message span {
  font-size: 2rem;
  display: block;
  margin-bottom: 0.5rem;
}

.success-message p {
  margin: 0;
}

/* Info Section */
.info-card {
  background: #f8f9fa;
  padding: 2rem;
  border-radius: 8px;
  margin-bottom: 2rem;
}

.info-item {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.info-item:last-child {
  margin-bottom: 0;
}

.info-icon {
  font-size: 1.5rem;
}

.info-content h3 {
  color: #1a5f2a;
  font-size: 1.1rem;
  margin: 0 0 0.5rem;
}

.info-content p {
  color: #555;
  margin: 0;
  line-height: 1.6;
}

.office-hours {
  background: #f8f9fa;
  padding: 2rem;
  border-radius: 8px;
  margin-bottom: 2rem;
}

.office-hours h3 {
  color: #1a5f2a;
  font-size: 1.2rem;
  margin: 0 0 1rem;
}

.office-hours ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.office-hours ul li {
  display: flex;
  justify-content: space-between;
  padding: 0.75rem 0;
  border-bottom: 1px solid #eee;
}

.office-hours ul li:last-child {
  border-bottom: none;
}

.office-hours ul li span:first-child {
  color: #333;
}

.office-hours ul li span:last-child {
  color: #666;
}

.social-media h3 {
  color: #1a5f2a;
  font-size: 1.2rem;
  margin: 0 0 1rem;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 45px;
  height: 45px;
  background: #1a5f2a;
  color: white;
  border-radius: 50%;
  font-size: 1.3rem;
  text-decoration: none;
  transition: all 0.3s ease;
}

.social-link:hover {
  background: #2d7a3e;
  transform: scale(1.1);
}

/* Map Section */
.map-section {
  background: #f8f9fa;
  padding: 4rem 2rem;
}

.map-container {
  max-width: 1200px;
  margin: 0 auto;
  text-align: center;
}

.map-container h2 {
  font-size: 2rem;
  color: #1a5f2a;
  margin: 0 0 2rem;
}

.map-placeholder {
  background: white;
  padding: 4rem 2rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.map-placeholder span {
  font-size: 4rem;
  display: block;
  margin-bottom: 1rem;
}

.map-placeholder p {
  color: #333;
  font-size: 1.2rem;
  margin: 0;
}

.map-note {
  color: #666 !important;
  font-size: 1rem !important;
  margin-top: 0.5rem !important;
}

/* Responsive */
@media (max-width: 768px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }
  
  .header-content h1 {
    font-size: 2rem;
  }
}
</style>
