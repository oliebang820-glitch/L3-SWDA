<template>
<div class="home-page">
  <!-- Hero Section -->
  <section class="hero-section">
    <div class="hero-content">
      <h1>Welcome to University of Kigali</h1>
      <p class="tagline">Shaping the Future Through Excellence in Education</p>
      <div class="hero-buttons">
        <router-link to="/about" class="btn btn-primary">Learn More</router-link>
        <router-link to="/contact" class="btn btn-secondary">Apply Now</router-link>
      </div>
    </div>
  </section>

  <!-- Quick Stats -->
  <section class="stats-section">
    <div class="stats-container">
      <div class="stat-item">
        <div class="stat-number">10,000+</div>
        <div class="stat-label">Students</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">50+</div>
        <div class="stat-label">Programs</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">200+</div>
        <div class="stat-label">Faculty</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">25+</div>
        <div class="stat-label">Years of Excellence</div>
      </div>
    </div>
  </section>

  <!-- Welcome Message -->
  <section class="welcome-section">
    <div class="welcome-container">
      <div class="welcome-content">
        <h2>Shape Your Future at University of Kigali</h2>
        <p>The University of Kigali is a premier institution of higher learning in Rwanda, committed to providing world-class education and fostering innovation. Since our founding in 1998, we have been dedicated to nurturing the next generation of leaders, thinkers, and change-makers.</p>
        <p>Our diverse range of programs, experienced faculty, and state-of-the-art facilities prepare students to excel in their chosen fields and make meaningful contributions to society.</p>
        <router-link to="/about" class="read-more">Read More About Us →</router-link>
      </div>
      <div class="welcome-image">
        <div class="image-placeholder">
          <span>🎓</span>
          <p>University Campus</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Programs Overview -->
  <section class="programs-section">
    <div class="programs-container">
      <h2>Academic Programs</h2>
      <p class="section-subtitle">Explore our diverse range of undergraduate and graduate programs</p>
      <div class="programs-grid">
        <div class="program-card">
          <div class="program-icon">💻</div>
          <h3>Computer Science</h3>
          <p>Software engineering, AI, data science, and cybersecurity</p>
        </div>
        <div class="program-card">
          <div class="program-icon">💼</div>
          <h3>Business Administration</h3>
          <p>Management, finance, marketing, and entrepreneurship</p>
        </div>
        <div class="program-card">
          <div class="program-icon">🏥</div>
          <h3>Health Sciences</h3>
          <p>Medicine, nursing, pharmacy, and public health</p>
        </div>
        <div class="program-card">
          <div class="program-icon">📊</div>
          <h3>Economics</h3>
          <p>Economics, statistics, and econometrics</p>
        </div>
        <div class="program-card">
          <div class="program-icon">🔬</div>
          <h3>Engineering</h3>
          <p>Civil, electrical, mechanical, and chemical engineering</p>
        </div>
        <div class="program-card">
          <div class="program-icon">📚</div>
          <h3>Education</h3>
          <p>Teaching, education management, and curriculum development</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Call to Action -->
  <section class="cta-section">
    <div class="cta-container">
      <h2>Ready to Start Your Journey?</h2>
      <p>Join thousands of students who have chosen University of Kigali for their higher education</p>
      <div class="cta-buttons">
        <router-link to="/contact" class="btn btn-primary">Apply Today</router-link>
        <router-link to="/contact" class="btn btn-outline">Schedule a Visit</router-link>
      </div>
    </div>
  </section>
</div>
</template>

<script>
export default {
  name: 'HomeSection'
}
</script>

<style scoped>
.home-page {
  margin: 0;
  padding: 0;
}

/* Hero Section */
.hero-section {
  background: linear-gradient(135deg, rgba(26, 95, 42, 0.9) 0%, rgba(45, 122, 62, 0.9) 100%),
              url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><rect fill="%231a5f2a" fill-opacity="0.1"/></svg>');
  padding: 6rem 2rem;
  text-align: center;
  color: white;
  position: relative;
}

.hero-content {
  max-width: 800px;
  margin: 0 auto;
}

.hero-content h1 {
  font-size: 3rem;
  margin: 0 0 1rem;
  color: white;
  font-weight: 700;
}

.tagline {
  font-size: 1.5rem;
  margin: 0 0 2rem;
  color: #ffd700;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  padding: 1rem 2rem;
  border-radius: 4px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-primary {
  background: #ffd700;
  color: #1a5f2a;
}

.btn-primary:hover {
  background: #ffed4a;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.btn-secondary {
  background: transparent;
  color: white;
  border: 2px solid white;
}

.btn-secondary:hover {
  background: white;
  color: #1a5f2a;
}

/* Stats Section */
.stats-section {
  background: #ffd700;
  padding: 3rem 2rem;
}

.stats-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 2rem;
  text-align: center;
}

.stat-item {
  padding: 1rem;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: 700;
  color: #1a5f2a;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 1rem;
  color: #333;
  font-weight: 500;
}

/* Welcome Section */
.welcome-section {
  padding: 5rem 2rem;
  background: #f8f9fa;
}

.welcome-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.welcome-content h2 {
  font-size: 2.5rem;
  color: #1a5f2a;
  margin: 0 0 1.5rem;
}

.welcome-content p {
  color: #555;
  line-height: 1.8;
  margin: 0 0 1rem;
  font-size: 1.1rem;
}

.read-more {
  color: #1a5f2a;
  text-decoration: none;
  font-weight: 600;
  display: inline-block;
  margin-top: 1rem;
}

.read-more:hover {
  color: #2d7a3e;
}

.welcome-image {
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-placeholder {
  width: 100%;
  max-width: 400px;
  height: 300px;
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  color: white;
}

.image-placeholder span {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.image-placeholder p {
  margin: 0;
  font-weight: 500;
}

/* Programs Section */
.programs-section {
  padding: 5rem 2rem;
}

.programs-container {
  max-width: 1200px;
  margin: 0 auto;
}

.programs-container h2 {
  font-size: 2.5rem;
  color: #1a5f2a;
  text-align: center;
  margin: 0 0 0.5rem;
}

.section-subtitle {
  text-align: center;
  color: #666;
  font-size: 1.1rem;
  margin: 0 0 3rem;
}

.programs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.program-card {
  background: white;
  border-radius: 8px;
  padding: 2rem;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.program-card:hover {
  transform: translateY(-5px);
}

.program-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.program-card h3 {
  color: #1a5f2a;
  margin: 0 0 0.75rem;
  font-size: 1.3rem;
}

.program-card p {
  color: #666;
  margin: 0;
  line-height: 1.6;
}

/* CTA Section */
.cta-section {
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  padding: 5rem 2rem;
  text-align: center;
  color: white;
}

.cta-container {
  max-width: 800px;
  margin: 0 auto;
}

.cta-container h2 {
  font-size: 2.5rem;
  margin: 0 0 1rem;
  color: white;
}

.cta-container p {
  font-size: 1.2rem;
  margin: 0 0 2rem;
  opacity: 0.9;
}

.cta-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.cta-buttons .btn-primary {
  background: #ffd700;
  color: #1a5f2a;
}

.cta-buttons .btn-outline {
  background: transparent;
  color: white;
  border: 2px solid white;
}

.cta-buttons .btn-outline:hover {
  background: white;
  color: #1a5f2a;
}

/* Responsive */
@media (max-width: 768px) {
  .hero-content h1 {
    font-size: 2rem;
  }
  
  .tagline {
    font-size: 1.2rem;
  }
  
  .welcome-container {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
  
  .welcome-content h2,
  .programs-container h2,
  .cta-container h2 {
    font-size: 2rem;
  }
  
  .stats-container {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
