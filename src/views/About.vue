<template>
<div class="about-page">
  <!-- Page Header -->
  <section class="page-header">
    <div class="header-content">
      <h1>About University of Kigali</h1>
      <p>Excellence in Education Since 1998</p>
    </div>
  </section>

  <!-- History Section -->
  <section class="history-section">
    <div class="section-container">
      <h2>Our History</h2>
      <div class="history-content">
        <div class="history-text">
          <p>The University of Kigali was established in 1998 with a vision to provide accessible, quality higher education to the people of Rwanda and the East African region. What started as a small institution with just three programs has grown into one of the leading universities in the region.</p>
          <p>Over the years, we have expanded our academic offerings to include undergraduate and graduate programs across various disciplines. Our commitment to excellence in education, research, and community service has earned us recognition both nationally and internationally.</p>
          <p>Today, the University of Kigali serves over 10,000 students with a team of over 200 dedicated faculty members. We continue to innovate and adapt to meet the evolving needs of our students and society.</p>
        </div>
        <div class="history-highlights">
          <div class="highlight-item">
            <span class="year">1998</span>
            <p>University Founded</p>
          </div>
          <div class="highlight-item">
            <span class="year">2005</span>
            <p>Graduate Programs Launched</p>
          </div>
          <div class="highlight-item">
            <span class="year">2010</span>
            <p>International Recognition</p>
          </div>
          <div class="highlight-item">
            <span class="year">2020</span>
            <p>10,000+ Alumni</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Mission Vision Section -->
  <section class="mv-section">
    <div class="mv-container">
      <div class="mv-card">
        <div class="mv-icon">🎯</div>
        <h3>Our Mission</h3>
        <p>To provide accessible, quality higher education that empowers students with knowledge, skills, and values to become responsible leaders and contribute meaningfully to the development of Rwanda and the global community.</p>
      </div>
      <div class="mv-card">
        <div class="mv-icon">👁️</div>
        <h3>Our Vision</h3>
        <p>To be a center of excellence in education, research, and innovation, recognized globally for producing graduates who make a positive impact on society.</p>
      </div>
      <div class="mv-card">
        <div class="mv-icon">💫</div>
        <h3>Our Values</h3>
        <ul>
          <li>Integrity and Academic Excellence</li>
          <li>Innovation and Creativity</li>
          <li>Social Responsibility</li>
          <li>Diversity and Inclusion</li>
          <li>Collaboration and Teamwork</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Academic Programs -->
  <section class="academics-section">
    <div class="section-container">
      <h2>Academic Programs</h2>
      <p class="section-subtitle">We offer a diverse range of programs across multiple disciplines</p>
      <div class="programs-list">
        <div class="program-item">
          <h3>Faculty of Computer Science</h3>
          <ul>
            <li>Computer Science</li>
            <li>Information Technology</li>
            <li>Software Engineering</li>
            <li>Data Science & AI</li>
            <li>Cybersecurity</li>
          </ul>
        </div>
        <div class="program-item">
          <h3>Faculty of Business</h3>
          <ul>
            <li>Business Administration</li>
            <li>Accounting & Finance</li>
            <li>Marketing</li>
            <li>Human Resource Management</li>
            <li>Entrepreneurship</li>
          </ul>
        </div>
        <div class="program-item">
          <h3>Faculty of Health Sciences</h3>
          <ul>
            <li>Medicine</li>
            <li>Nursing</li>
            <li>Pharmacy</li>
            <li>Public Health</li>
            <li>Medical Laboratory</li>
          </ul>
        </div>
        <div class="program-item">
          <h3>Faculty of Engineering</h3>
          <ul>
            <li>Civil Engineering</li>
            <li>Electrical Engineering</li>
            <li>Mechanical Engineering</li>
            <li>Chemical Engineering</li>
            <li>Architecture</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- Leadership Section -->
  <section class="leadership-section">
    <div class="section-container">
      <h2>University Leadership</h2>
      <div class="leadership-grid">
        <div class="leader-card">
          <div class="leader-photo">
            <span>👨‍🎓</span>
          </div>
          <h3>Prof. John Musoni</h3>
          <p class="position">Vice Chancellor</p>
          <p class="bio">Ph.D. in Education Management, 20+ years of academic leadership</p>
        </div>
        <div class="leader-card">
          <div class="leader-photo">
            <span>👩‍🎓</span>
          </div>
          <h3>Dr. Marie Umutoni</h3>
          <p class="position">Deputy Vice Chancellor (Academic)</p>
          <p class="bio">Ph.D. in Computer Science, expert in AI research</p>
        </div>
        <div class="leader-card">
          <div class="leader-photo">
            <span>👨‍🎓</span>
          </div>
          <h3>Prof. David Kareem</h3>
          <p class="position">Deputy Vice Chancellor (Research)</p>
          <p class="bio">Ph.D. in Engineering, published 100+ research papers</p>
        </div>
        <div class="leader-card">
          <div class="leader-photo">
            <span>👩‍🎓</span>
          </div>
          <h3>Mrs. Grace Mukamana</h3>
          <p class="position">Registrar</p>
          <p class="bio">MBA in Educational Administration, 15+ years experience</p>
        </div>
      </div>
    </div>
  </section>

  <!-- CTA Section -->
  <section class="cta-section">
    <div class="cta-content">
      <h2>Join Our Community</h2>
      <p>Discover your potential at University of Kigali</p>
      <router-link to="/contact" class="btn-cta">Get in Touch</router-link>
    </div>
  </section>
</div>
</template>

<script>
export default {
  name: 'AboutSection'
}
</script>

<style scoped>
.about-page {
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

/* Section Common Styles */
.section-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 5rem 2rem;
}

.section-container h2 {
  font-size: 2.5rem;
  color: #1a5f2a;
  text-align: center;
  margin: 0 0 1rem;
}

.section-subtitle {
  text-align: center;
  color: #666;
  font-size: 1.1rem;
  margin: 0 0 3rem;
}

/* History Section */
.history-section {
  background: #f8f9fa;
}

.history-content {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 4rem;
  align-items: start;
}

.history-text p {
  color: #555;
  line-height: 1.8;
  margin: 0 0 1.5rem;
  font-size: 1.05rem;
}

.history-text p:first-child {
  font-size: 1.15rem;
  color: #333;
  font-weight: 500;
}

.history-highlights {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.highlight-item {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.highlight-item .year {
  display: block;
  font-size: 1.8rem;
  font-weight: 700;
  color: #ffd700;
  margin-bottom: 0.5rem;
}

.highlight-item p {
  margin: 0;
  color: #555;
  font-weight: 500;
}

/* Mission Vision Section */
.mv-section {
  background: #1a5f2a;
  padding: 5rem 2rem;
}

.mv-container {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.mv-card {
  background: rgba(255, 255, 255, 0.1);
  padding: 2rem;
  border-radius: 8px;
  text-align: center;
}

.mv-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.mv-card h3 {
  color: #ffd700;
  font-size: 1.5rem;
  margin: 0 0 1rem;
}

.mv-card p,
.mv-card ul {
  color: #e8e8e8;
  line-height: 1.6;
}

.mv-card ul {
  text-align: left;
  padding-left: 1.5rem;
}

.mv-card ul li {
  margin-bottom: 0.5rem;
}

/* Academics Section */
.academics-section {
  background: white;
}

.programs-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.program-item {
  background: #f8f9fa;
  padding: 2rem;
  border-radius: 8px;
}

.program-item h3 {
  color: #1a5f2a;
  font-size: 1.3rem;
  margin: 0 0 1rem;
}

.program-item ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.program-item ul li {
  padding: 0.5rem 0;
  color: #555;
  border-bottom: 1px solid #eee;
}

.program-item ul li:last-child {
  border-bottom: none;
}

/* Leadership Section */
.leadership-section {
  background: #f8f9fa;
}

.leadership-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.leader-card {
  background: white;
  padding: 2rem;
  border-radius: 8px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.leader-photo {
  width: 120px;
  height: 120px;
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  border-radius: 50%;
  margin: 0 auto 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.leader-photo span {
  font-size: 3rem;
}

.leader-card h3 {
  color: #1a5f2a;
  margin: 0 0 0.5rem;
}

.leader-card .position {
  color: #ffd700;
  font-weight: 600;
  margin: 0 0 0.5rem;
}

.leader-card .bio {
  color: #666;
  font-size: 0.9rem;
  margin: 0;
}

/* CTA Section */
.cta-section {
  background: linear-gradient(135deg, #ffd700 0%, #ffed4a 100%);
  padding: 4rem 2rem;
  text-align: center;
}

.cta-content h2 {
  font-size: 2rem;
  color: #1a5f2a;
  margin: 0 0 0.5rem;
}

.cta-content p {
  font-size: 1.1rem;
  color: #333;
  margin: 0 0 1.5rem;
}

.btn-cta {
  display: inline-block;
  background: #1a5f2a;
  color: white;
  padding: 1rem 2rem;
  border-radius: 4px;
  text-decoration: none;
  font-weight: 600;
  transition: all 0.3s ease;
}

.btn-cta:hover {
  background: #2d7a3e;
  transform: translateY(-2px);
}

/* Responsive */
@media (max-width: 768px) {
  .header-content h1 {
    font-size: 2rem;
  }
  
  .history-content {
    grid-template-columns: 1fr;
  }
  
  .section-container h2 {
    font-size: 2rem;
  }
}
</style>
