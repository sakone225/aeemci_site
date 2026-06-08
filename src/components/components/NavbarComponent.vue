<template>
  <!-- Header -->
  <header class="header" :class="{ 'scrolled': isScrolled }">
    <div class="header-glow"></div>
    
    <div class="container">
      <!-- Logo -->
      <div class="nav-brand">
        <div class="logo-container">
          <img src="../../assets/aeemci.jpeg" width="75" alt="AEEMCI Logo">
          <div class="logo-shine"></div>
        </div>
        <div class="brand-text">
          <h1 class="logo">AEEMCI</h1>
          <p class="tagline">Association des Élèves et Étudiants Musulmans de Côte d'Ivoire</p>
        </div>
      </div>

      <!-- Mobile hamburger menu -->
      <button 
        class="mobile-menu-btn" 
        @click="toggleMobileMenu" 
        :class="{ active: isMobileMenuOpen }"
        aria-label="Menu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <!-- Navigation -->
      <nav class="nav-menu" :class="{ 'mobile-open': isMobileMenuOpen }">
        <!-- Accueil -->
        <div class="nav-item">
          <a href="/" class="nav-link" @click="closeMobileMenu">
            <span class="link-text">Accueil</span>
            <span class="link-underline"></span>
          </a>
        </div>

        <!-- A Propos -->
        <div class="nav-item has-dropdown">
          <a href="#" class="nav-link" @click="toggleDropdown('apropos', $event)">
            <span class="link-text">À Propos</span>
            <span class="dropdown-arrow" :class="{ 'rotated': activeDropdown === 'apropos' }">
              <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
                <path d="M2 4L6 8L10 4" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </span>
            <span class="link-underline"></span>
          </a>
          <div class="dropdown" :class="{ 'mobile-open': activeDropdown === 'apropos' }">
            <div class="dropdown-content">
              <a href="/charte" @click="closeMobileMenu">
                <span class="dropdown-icon">📜</span>
                <span>Charte</span>
              </a>
              <a href="/historique" @click="closeMobileMenu">
                <span class="dropdown-icon">📚</span>
                <span>Historiques</span>
              </a>
              <a href="/organigramme" @click="closeMobileMenu">
                <span class="dropdown-icon">🏢</span>
                <span>Organigramme</span>
              </a>
              <a href="/organes" @click="closeMobileMenu">
                <span class="dropdown-icon">⚙️</span>
                <span>Organes</span>
              </a>
              <a href="/bureau" @click="closeMobileMenu">
                <span class="dropdown-icon">👥</span>
                <span>Comité Exécutif</span>
              </a>
              <a href="/cellules" @click="closeMobileMenu">
                <span class="dropdown-icon">🔬</span>
                <span>Cellules Spécialisées</span>
              </a>
              <a href="/cartographie" @click="closeMobileMenu">
                <span class="dropdown-icon">🗺️</span>
                <span>Cartographie</span>
              </a>
            </div>
          </div>
        </div>

        <!-- Médiathèque -->
        <div class="nav-item has-dropdown">
          <a href="#" class="nav-link" @click="toggleDropdown('mediatheque', $event)">
            <span class="link-text">Médiathèque</span>
            <span class="dropdown-arrow" :class="{ 'rotated': activeDropdown === 'mediatheque' }">
              <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
                <path d="M2 4L6 8L10 4" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </span>
            <span class="link-underline"></span>
          </a>
          <div class="dropdown" :class="{ 'mobile-open': activeDropdown === 'mediatheque' }">
            <div class="dropdown-content">
              <a href="/tv" @click="closeMobileMenu">
                <span class="dropdown-icon">📺</span>
                <span>AEEMCI TV</span>
              </a>
              <a href="/images" @click="closeMobileMenu">
                <span class="dropdown-icon">🖼️</span>
                <span>Images</span>
              </a>
              <a href="/videos" @click="closeMobileMenu">
                <span class="dropdown-icon">🎥</span>
                <span>Vidéos</span>
              </a>
            </div>
          </div>
        </div>

        <!-- Inscription -->
        <div class="nav-item has-dropdown">
          <a href="#" class="nav-link" @click="toggleDropdown('activite', $event)">
            <span class="link-text">Inscription</span>
            <span class="dropdown-arrow" :class="{ 'rotated': activeDropdown === 'activite' }">
              <svg width="12" height="12" viewBox="0 0 12 12" fill="none">
                <path d="M2 4L6 8L10 4" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </span>
            <span class="link-underline"></span>
          </a>
          <div class="dropdown" :class="{ 'mobile-open': activeDropdown === 'activite' }">
            <div class="dropdown-content">
              <a target="_blank" href="https://senafoi.aeemci-ce.ci/" @click="closeMobileMenu">
                <span class="dropdown-icon">🕌</span>
                <span>SENAFOI</span>
              </a>
              <a href="http://militant.aeemci-ce.ci/cima" @click="closeMobileMenu">
                <span class="dropdown-icon">🎓</span>
                <span>CIMA</span>
              </a>
              <a href="/carte_membre" @click="closeMobileMenu">
                <span class="dropdown-icon">🪪</span>
                <span>Carte de Membre</span>
              </a>
              <a href="/verification_carte" @click="closeMobileMenu">
                <span class="dropdown-icon">✅</span>
                <span>Vérification de Carte</span>
              </a>
              <a target="_blank" href="https://email.aeemci-ce.ci/" @click="closeMobileMenu">
                <span class="dropdown-icon">📧</span>
                <span>Webmail Aeemci</span>
              </a>
            </div>
          </div>
        </div>

        <!-- Contact -->
        <div class="nav-item">
          <a href="/contact" class="nav-link" @click="closeMobileMenu">
            <span class="link-text">Contact</span>
            <span class="link-underline"></span>
          </a>
        </div>

        <!-- Mobile actions -->
        <div class="header-actions mobile-actions">
          <a href="/don">
            <button class="btn btn-don">
              <span class="btn-icon">💚</span>
              <span>Faire un don</span>
              <div class="btn-pulse"></div>
            </button>
          </a>
          <a href="http://militant.aeemci-ce.ci/">
            <button class="btn btn-primary">
              <span class="btn-icon">👤</span>
              <span>Espace Militant</span>
            </button>
          </a>
        </div>
      </nav>

      <!-- Desktop actions -->
      <div class="header-actions desktop-actions">
        <a href="/don">
          <button class="btn btn-don">
            <span class="btn-icon">💚</span>
            <span>Faire un don</span>
            <div class="btn-pulse"></div>
          </button>
        </a>
        <a href="http://militant.aeemci-ce.ci/">
          <button class="btn btn-primary">
            <span class="btn-icon">👤</span>
            <span>Espace Militant</span>
          </button>
        </a>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isMobileMenuOpen = ref(false)
const activeDropdown = ref(null)
const isScrolled = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
  if (!isMobileMenuOpen.value) {
    activeDropdown.value = null
  }
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
  activeDropdown.value = null
}

const toggleDropdown = (dropdown, event) => {
  if (window.innerWidth <= 768) {
    event.preventDefault()
    activeDropdown.value = activeDropdown.value === dropdown ? null : dropdown
  }
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
/* Container */
.container {
  max-width: 1450px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
  z-index: 10;
}

/* Header */
.header {
  position: sticky;
  top: 0;
  z-index: 1000;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  color: #1a1a1a;
  padding: 1.25rem 0;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  border-bottom: 1px solid rgba(1, 132, 4, 0.1);
}

.header::before {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, #018404, #fb923c, #fbbf24, #018404);
  background-size: 200% 100%;
  animation: gradientMove 3s ease infinite;
}

@keyframes gradientMove {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.header.scrolled {
  padding: 0.75rem 0;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  background: rgba(255, 255, 255, 0.98);
}

.header-glow {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 80%;
  height: 100%;
  background: radial-gradient(ellipse at center, rgba(251, 146, 60, 0.1) 0%, transparent 70%);
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.header.scrolled .header-glow {
  opacity: 1;
}

/* Logo */
.nav-brand {
  display: flex;
  align-items: center;
  gap: 1rem;
  animation: slideInLeft 0.6s ease-out;
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.logo-container {
  position: relative;
  overflow: hidden;
  border-radius: 12px;
  transition: transform 0.3s ease;
}

.logo-container:hover {
  transform: scale(1.05) rotate(2deg);
}

.logo-container img {
  display: block;
  transition: transform 0.3s ease;
}

.logo-shine {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transform: rotate(45deg);
  animation: shine 3s ease-in-out infinite;
}

@keyframes shine {
  0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
  100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
}

.brand-text {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.logo {
  font-size: 1.8rem;
  font-weight: 900;
  margin: 0;
  background: linear-gradient(135deg, #018404, #fb923c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: -0.5px;
}

.tagline {
  font-size: 0.85rem;
  color: #666;
  margin: 0;
  font-weight: 500;
}

/* Hamburger */
.mobile-menu-btn {
  display: none;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  width: 44px;
  height: 44px;
  background: linear-gradient(135deg, #018404, #016a03);
  border: none;
  border-radius: 12px;
  cursor: pointer;
  z-index: 1001;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
}

.mobile-menu-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 6px 20px rgba(1, 132, 4, 0.4);
}

.mobile-menu-btn span {
  width: 24px;
  height: 3px;
  background: white;
  border-radius: 2px;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  margin: 3px 0;
}

.mobile-menu-btn.active {
  background: linear-gradient(135deg, #fb923c, #fbbf24);
}

.mobile-menu-btn.active span:nth-child(1) {
  transform: rotate(45deg) translate(8px, 8px);
}

.mobile-menu-btn.active span:nth-child(2) {
  opacity: 0;
  transform: translateX(-20px);
}

.mobile-menu-btn.active span:nth-child(3) {
  transform: rotate(-45deg) translate(8px, -8px);
}

/* Navigation */
.nav-menu {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.nav-item {
  position: relative;
}

.nav-link {
  position: relative;
  color: #1a1a1a;
  text-decoration: none;
  font-weight: 600;
  padding: 0.75rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  border-radius: 8px;
  transition: all 0.3s ease;
}

.nav-link:hover {
  color: #018404;
  background: rgba(1, 132, 4, 0.05);
}

.link-text {
  position: relative;
  z-index: 1;
}

.link-underline {
  position: absolute;
  bottom: 8px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 3px;
  background: linear-gradient(90deg, #018404, #fb923c);
  border-radius: 2px;
  transition: width 0.3s ease;
}

.nav-link:hover .link-underline {
  width: 60%;
}

.dropdown-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s ease;
}

.dropdown-arrow.rotated {
  transform: rotate(180deg);
}

.dropdown-arrow svg {
  stroke: currentColor;
}

/* Dropdown Desktop */
.dropdown {
  position: absolute;
  top: calc(100% + 0.5rem);
  left: 0;
  background: white;
  border-radius: 16px;
  min-width: 240px;
  overflow: hidden;
  opacity: 0;
  transform: translateY(-10px);
  pointer-events: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  border: 1px solid rgba(1, 132, 4, 0.1);
  z-index: 200;
}

.nav-item.has-dropdown:hover .dropdown {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
}

.dropdown-content {
  padding: 0.5rem;
}

.dropdown a {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.875rem 1rem;
  color: #1a1a1a;
  text-decoration: none;
  font-weight: 600;
  border-radius: 10px;
  transition: all 0.2s ease;
  position: relative;
  overflow: hidden;
}

.dropdown a::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(1, 132, 4, 0.1), transparent);
  transition: left 0.5s ease;
}

.dropdown a:hover::before {
  left: 100%;
}

.dropdown a:hover {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), rgba(251, 146, 60, 0.1));
  color: #018404;
  transform: translateX(4px);
}

.dropdown-icon {
  font-size: 1.25rem;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: rgba(1, 132, 4, 0.1);
  border-radius: 8px;
  transition: all 0.2s ease;
}

.dropdown a:hover .dropdown-icon {
  background: linear-gradient(135deg, #018404, #fb923c);
  transform: scale(1.1) rotate(5deg);
}

/* Buttons */
.header-actions {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
  font-size: 0.95rem;
}

.btn::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transition: width 0.6s, height 0.6s;
}

.btn:hover::before {
  width: 300px;
  height: 300px;
}

.btn-icon {
  font-size: 1.25rem;
  display: flex;
  align-items: center;
}

.btn-primary {
  background: linear-gradient(135deg, #fb923c, #fbbf24);
  color: white;
  box-shadow: 0 4px 15px rgba(251, 146, 60, 0.3);
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(251, 146, 60, 0.5);
}

.btn-don {
  background: white;
  color: #018404;
  border: 2px solid #018404;
  position: relative;
}

.btn-don:hover {
  background: #018404;
  color: white;
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(1, 132, 4, 0.3);
}

.btn-pulse {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 100%;
  height: 100%;
  border-radius: 12px;
  border: 2px solid #018404;
  animation: pulse 2s ease-out infinite;
  pointer-events: none;
}

@keyframes pulse {
  0% {
    transform: translate(-50%, -50%) scale(1);
    opacity: 1;
  }
  100% {
    transform: translate(-50%, -50%) scale(1.3);
    opacity: 0;
  }
}

/* Responsive */
.mobile-actions { display: none; }
.desktop-actions { display: flex; }

/* Tablet */
@media (max-width: 1024px) {
  .nav-menu { gap: 0.25rem; }
  .nav-link { padding: 0.75rem 0.75rem; font-size: 0.95rem; }
  .tagline { font-size: 0.75rem; }
}

/* Mobile */
@media (max-width: 768px) {
  .container { padding: 0 1rem; }
  .logo { font-size: 1.5rem; }
  .tagline { display: none; }
  .mobile-menu-btn { display: flex; }
  .desktop-actions { display: none; }

  .nav-menu {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100vh;
    background: linear-gradient(135deg, #018404 0%, #016a03 100%);
    flex-direction: column;
    justify-content: flex-start;
    align-items: stretch;
    gap: 0;
    padding: 100px 1.5rem 2rem;
    transform: translateX(-100%);
    transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    overflow-y: auto;
  }

  .nav-menu.mobile-open {
    transform: translateX(0);
  }

  .nav-item {
    width: 100%;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }

  .nav-link {
    padding: 1.25rem 1rem;
    justify-content: space-between;
    font-size: 1.1rem;
    color: white;
    background: transparent;
  }

  .nav-link:hover {
    background: rgba(255, 255, 255, 0.1);
    color: #fbbf24;
  }

  .link-underline { display: none; }

  .dropdown {
    position: static;
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(10px);
    border-radius: 12px;
    margin: 0.5rem 0;
    min-width: auto;
    width: 100%;
    opacity: 0;
    max-height: 0;
    transform: none;
    pointer-events: none;
    transition: all 0.3s ease;
    box-shadow: none;
    overflow: hidden;
    border: none;
  }

  .dropdown.mobile-open {
    opacity: 1;
    max-height: 500px;
    pointer-events: auto;
  }

  .dropdown-content {
    padding: 0.5rem;
  }

  .dropdown a {
    color: white;
    padding: 1rem;
    border-radius: 8px;
  }

  .dropdown a:hover {
    background: rgba(255, 255, 255, 0.15);
    color: #fbbf24;
    transform: translateX(8px);
  }

  .dropdown-icon {
    background: rgba(255, 255, 255, 0.15);
  }

  .mobile-actions {
    display: flex;
    flex-direction: column;
    gap: 1rem;
    margin-top: 2rem;
    width: 100%;
  }

  .mobile-actions a {
    width: 100%;
  }

  .mobile-actions .btn {
    width: 100%;
    padding: 1.25rem;
    font-size: 1.1rem;
    justify-content: center;
  }
}

/* Small mobile */
@media (max-width: 480px) {
  .container { padding: 0 1rem; }
  .logo-container img { width: 60px; }
  .logo { font-size: 1.3rem; }
}
</style>