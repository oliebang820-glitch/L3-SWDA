<template>
<header class="university-header">
  <div class="header-container">
    <div class="logo-section">
      <div class="logo">
        <span class="logo-icon">🎓</span>
        <div class="logo-text">
          <h1>University of Kigali</h1>
          <p>Excellence in Education</p>
        </div>
      </div>
    </div>
    <nav class="navigation">
      <ul class="nav-links">
        <li><router-link to="/">Home</router-link></li>
        <li><router-link to="/about">About</router-link></li>
        <li><router-link to="/contact">Contact</router-link></li>
        <li><router-link to="/login" class="login-btn">Student Portal</router-link></li>
      </ul>
    </nav>
    <button class="mobile-menu-toggle" @click="toggleMobileMenu">
      ☰
    </button>
  </div>
  <div class="mobile-nav" v-if="mobileMenuOpen">
    <ul class="nav-links-mobile">
      <li><router-link to="/" @click="closeMobileMenu">Home</router-link></li>
      <li><router-link to="/about" @click="closeMobileMenu">About</router-link></li>
      <li><router-link to="/contact" @click="closeMobileMenu">Contact</router-link></li>
      <li><router-link to="/login" @click="closeMobileMenu">Student Portal</router-link></li>
    </ul>
  </div>
</header>
</template>

<script>
export default {
  name: 'AppHeader',
  data() {
    return {
      mobileMenuOpen: false
    }
  },
  methods: {
    toggleMobileMenu() {
      this.mobileMenuOpen = !this.mobileMenuOpen
    },
    closeMobileMenu() {
      this.mobileMenuOpen = false
    }
  }
}
</script>

<style scoped>
.university-header {
  background: linear-gradient(135deg, #1a5f2a 0%, #2d7a3e 100%);
  color: white;
  padding: 0;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
  position: sticky;
  top: 0;
  z-index: 1000;
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo-section {
  flex: 1;
}

.logo {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo-icon {
  font-size: 2.5rem;
}

.logo-text h1 {
  margin: 0;
  font-size: 1.4rem;
  font-weight: 700;
  color: #ffd700;
}

.logo-text p {
  margin: 0;
  font-size: 0.75rem;
  color: #e8e8e8;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.navigation {
  flex: 1;
  display: flex;
  justify-content: flex-end;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 2rem;
  margin: 0;
  padding: 0;
  align-items: center;
}

.nav-links li a {
  color: white;
  text-decoration: none;
  font-weight: 500;
  font-size: 1rem;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: all 0.3s ease;
}

.nav-links li a:hover {
  background: rgba(255, 255, 255, 0.15);
  color: #ffd700;
}

.login-btn {
  background: #ffd700;
  color: #1a5f2a !important;
  font-weight: 600 !important;
  padding: 0.6rem 1.2rem !important;
  border-radius: 4px;
}

.login-btn:hover {
  background: #ffed4a !important;
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
}

.mobile-menu-toggle {
  display: none;
  background: none;
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
}

.mobile-nav {
  display: none;
  background: #164a21;
  padding: 1rem;
}

.nav-links-mobile {
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav-links-mobile li {
  padding: 0.75rem 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
}

.nav-links-mobile li a {
  color: white;
  text-decoration: none;
  display: block;
  font-weight: 500;
}

@media (max-width: 768px) {
  .navigation {
    display: none;
  }
  
  .mobile-menu-toggle {
    display: block;
  }
  
  .mobile-nav {
    display: block;
  }
  
  .logo-text h1 {
    font-size: 1.1rem;
  }
  
  .logo-text p {
    display: none;
  }
}
</style>
