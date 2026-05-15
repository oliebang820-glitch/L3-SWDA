<template>
<footer class="university-footer">
  <div class="footer-content">
    <div class="footer-section">
      <h3>University of Kigali</h3>
      <p>Committed to excellence in education, research, and community service since 1998.</p>
    </div>
    
    <div class="footer-section">
      <h4>Quick Links</h4>
      <ul>
        <li><router-link to="/">Home</router-link></li>
        <li><router-link to="/about">About Us</router-link></li>
        <li><router-link to="/contact">Contact</router-link></li>
        <li><router-link to="/login">Student Portal</router-link></li>
      </ul>
    </div>
    
    <div class="footer-section">
      <h4>Academics</h4>
      <ul>
        <li><a href="#">Undergraduate Programs</a></li>
        <li><a href="#">Graduate Programs</a></li>
        <li><a href="#">Online Learning</a></li>
        <li><a href="#">Continuing Education</a></li>
      </ul>
    </div>
    
    <div class="footer-section">
      <h4>Contact Us</h4>
      <ul class="contact-info">
        <li>📍 KG 123 Street, Kigali, Rwanda</li>
        <li>📞 +250 788 123 456</li>
        <li>✉️ admissions@uok.ac.rw</li>
        <li>🌐 www.uok.ac.rw</li>
      </ul>
    </div>
  </div>
  
  <div class="footer-bottom">
    <p>&copy; {{ currentYear }} University of Kigali. All rights reserved.</p>
    <div class="footer-links">
      <a href="#">Privacy Policy</a>
      <a href="#">Terms of Use</a>
      <a href="#">Accessibility</a>
    </div>
  </div>
</footer>
</template>

<script>
export default {
  name: 'AppFooter',
  computed: {
    currentYear() {
      return new Date().getFullYear()
    }
  }
}
</script>

<style scoped>
.university-footer {
  background: #1a1a2e;
  color: white;
  padding: 3rem 0 0;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem 2rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.footer-section h3 {
  color: #ffd700;
  font-size: 1.5rem;
  margin: 0 0 1rem;
}

.footer-section h4 {
  color: #ffd700;
  font-size: 1.1rem;
  margin: 0 0 1rem;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.footer-section p {
  color: #ccc;
  line-height: 1.6;
  margin: 0;
}

.footer-section ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-section ul li {
  padding: 0.5rem 0;
}

.footer-section ul li a,
.footer-section ul li router-link {
  color: #ccc;
  text-decoration: none;
  transition: color 0.3s ease;
}

.footer-section ul li a:hover,
.footer-section ul li router-link:hover {
  color: #ffd700;
}

.contact-info li {
  color: #ccc;
  font-size: 0.9rem;
}

.footer-bottom {
  background: #0f0f1a;
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-bottom p {
  margin: 0;
  color: #888;
}

.footer-links {
  display: flex;
  gap: 1.5rem;
}

.footer-links a {
  color: #888;
  text-decoration: none;
  font-size: 0.9rem;
  transition: color 0.3s ease;
}

.footer-links a:hover {
  color: #ffd700;
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
  }
  
  .footer-bottom {
    flex-direction: column;
    text-align: center;
  }
}
</style>
