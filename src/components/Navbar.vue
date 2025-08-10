<template>
  <nav class="navbar">
    <div class="container">
      <!-- <router-link to="/" class="logo-container">
      </router-link> -->
      <div class="nav-links" :class="{ 'active': isMenuOpen }">
        <router-link to="/" class="nav-link" @click="closeMenu">Accueil</router-link>
        <router-link to="/a-propos" class="nav-link" @click="closeMenu">À Propos</router-link>
        <a href="#projects" class="nav-link" @click="handleNavLinkClick('projects')">Projets</a>
        <router-link to="/contact" class="nav-link" @click="closeMenu">Contact</router-link>
      </div>
      <div class="menu-toggle" @click="toggleMenu">
        <span :class="{ 'open': isMenuOpen }"></span>
        <span :class="{ 'open': isMenuOpen }"></span>
        <span :class="{ 'open': isMenuOpen }"></span>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'Navbar',
  data() {
    return {
      isMenuOpen: false
    };
  },
  methods: {
    toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen;
      document.body.style.overflow = this.isMenuOpen ? 'hidden' : '';
    },
    closeMenu() {
      this.isMenuOpen = false;
      document.body.style.overflow = '';
    },
    handleNavLinkClick(section) {
      this.closeMenu();
      if (this.$route.path !== '/') {
        this.$router.push('/');
        // Wait for the route to change before scrolling
        this.$nextTick(() => {
          this.scrollToSection(section);
        });
      } else {
        this.scrollToSection(section);
      }
    },
    scrollToSection(section) {
      const element = document.getElementById(section);
      if (element) {
        window.scrollTo({
          top: element.offsetTop - 70, // Adjust for fixed header
          behavior: 'smooth'
        });
      }
    },
    closeOnOutsideClick(event) {
      if (this.isMenuOpen && !event.target.closest('.navbar')) {
        this.closeMenu();
      }
    }
  },
  mounted() {
    // Close menu when clicking outside
    document.addEventListener('click', this.closeOnOutsideClick);
  },
  beforeUnmount() {
    document.removeEventListener('click', this.closeOnOutsideClick);
  }
};
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: rgba(255, 255, 255, 0.98);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  z-index: 1000;
  padding: 10px 0;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  min-height: 70px;
}

.navbar .container {
  display: flex;
  align-items: center;
  justify-content: space-between; /* Space between logo and nav */
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 40px;
  height: 100%;
}


.logo-img {
  height: 44px; /* Slightly reduced to fit within container */
  width: auto;
  max-width: 150px; /* Control maximum width */
  object-fit: contain;
  transition: transform 0.3s ease;
}

.logo-container:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary-color);
  transition: color 0.3s ease;
  margin: 0;
  line-height: 1;
}

.logo a:hover {
  opacity: 0.8;
}

.nav-links {
  display: flex;
  gap: 35px;
  align-items: center;
  margin: 0;
  padding: 0;
  list-style: none;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin-left: auto; /* Push nav to the right */
}

.nav-link {
  color: var(--dark-color);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.95rem;
  padding: 12px 12px;
  margin: 0 2px;
  white-space: nowrap;
  letter-spacing: 0.3px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  position: relative;
  transition: none;
}

.nav-link:hover {
  color: var(--primary-color);
  background: transparent;
  transform: none;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--primary-color);
  transition: width 0.3s ease;
}

.nav-link:hover::after,
.nav-link:focus::after {
  width: 100%;
}

.nav-link:hover {
  color: var(--primary-color);
}

/* Active link styles */
.router-link-active {
  color: var(--primary-color);
  font-weight: 500;
  background: rgba(58, 134, 255, 0.1);
  border-radius: 4px;
}

.router-link-active:hover {
  background: rgba(58, 134, 255, 0.15);
}

/* Mobile menu styles */
.menu-toggle {
  display: none;
  flex-direction: column;
  justify-content: space-between;
  width: 30px;
  height: 20px;
  cursor: pointer;
  z-index: 1001;
}

.menu-toggle span {
  display: block;
  width: 100%;
  height: 2px;
  background-color: var(--dark-color);
  transition: all 0.3s ease;
  transform-origin: left center;
}

.menu-toggle .open:nth-child(1) {
  transform: rotate(45deg) translateY(-2px);
}

.menu-toggle .open:nth-child(2) {
  opacity: 0;
}

.menu-toggle .open:nth-child(3) {
  transform: rotate(-45deg) translateY(2px);
}

/* Responsive styles */
@media (max-width: 992px) {
  .navbar .container {
    justify-content: space-between;
  }
  
  .nav-links {
    margin-left: 0;
    gap: 20px;
  }
  
  .nav-links {
    position: fixed;
    top: 0;
    right: -300px;
    width: 280px;
    height: 100vh;
    background: white;
    flex-direction: column;
    justify-content: center;
    padding: 80px 40px;
    box-shadow: -5px 0 30px rgba(0, 0, 0, 0.1);
    transition: right 0.4s cubic-bezier(0.25, 0.8, 0.25, 1);
    z-index: 1000;
  }

  .nav-links.active {
    right: 0;
  }

  .nav-link {
    font-size: 1.2rem;
    margin: 15px 0;
  }

  .menu-toggle {
    display: flex;
  }
}

/* Dark mode support */
@media (prefers-color-scheme: dark) {
  .navbar {
    background: rgba(20, 20, 30, 0.95);
  }
  
  .nav-link {
    color: #f0f0f0;
  }
  
  .menu-toggle span {
    background-color: #f0f0f0;
  }
  
  @media (max-width: 992px) {
    .nav-links {
      background: #1a1a2e;
    }
  }
}
</style>
