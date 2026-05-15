<template>
  <div id="app">
    <Header />

    <main>
      <router-view />
    </main>

    <Footer />
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    Header,
    Footer
  }
}
</script>

<style>
/* Global Reset and Base Styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  font-size: 16px;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  line-height: 1.6;
  color: #333;
  background: #fff;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
  padding: 0;
}

/* Typography */
h1, h2, h3, h4, h5, h6 {
  font-weight: 700;
  line-height: 1.3;
}

a {
  color: #1a5f2a;
  text-decoration: none;
  transition: color 0.3s ease;
}

a:hover {
  color: #2d7a3e;
}

/* Button Base Styles */
button {
  font-family: inherit;
  cursor: pointer;
}

/* Input Base Styles */
input, textarea, select {
  font-family: inherit;
}

/* Utility Classes */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* University Color Scheme */
:root {
  --primary-green: #1a5f2a;
  --secondary-green: #2d7a3e;
  --accent-gold: #ffd700;
  --accent-gold-light: #ffed4a;
  --dark-bg: #1a1a2e;
  --light-bg: #f8f9fa;
}

/* Scrollbar Styling */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: #1a5f2a;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #2d7a3e;
}

/* Focus Styles */
:focus-visible {
  outline: 2px solid #1a5f2a;
  outline-offset: 2px;
}

/* Selection */
::selection {
  background: #1a5f2a;
  color: white;
}
</style>
