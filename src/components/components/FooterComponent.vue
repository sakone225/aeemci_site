<template>
  <footer class="footer">
    <!-- Animated Background -->
    <div class="footer-background">
      <div class="footer-pattern"></div>
      <div class="footer-glow-1"></div>
      <div class="footer-glow-2"></div>
    </div>

    <div class="container">
      <!-- Main Footer Content -->
      <div class="footer-main">
        <div class="footer-content">
          <!-- About Section -->
          <div class="footer-section about-section">
            <div class="footer-logo">
              <div class="logo-wrapper">
                <img 
                  src="https://upload.wikimedia.org/wikipedia/fr/4/42/Logo_AEEMCI.jpeg" 
                  alt="AEEMCI" 
                  class="logo-img"
                />
                <div class="logo-glow"></div>
              </div>
              <div class="logo-text-wrapper">
                <span class="logo-text">AEEMCI</span>
                <span class="logo-tagline">Excellence & Foi</span>
              </div>
            </div>
            <p class="footer-description">
              L'Association des Élèves et Étudiants Musulmans de Côte d'Ivoire œuvre 
              pour l'épanouissement de la jeunesse musulmane dans l'excellence académique 
              et les valeurs islamiques depuis 1975.
            </p>
            
            <!-- Social Links -->
            <div class="footer-social">
              <h4 class="social-title">Suivez-nous</h4>
              <div class="social-links">
                <a 
                  v-for="social in socialLinks" 
                  :key="social.name"
                  :href="social.url" 
                  target="_blank"
                  class="social-link"
                  :title="social.name"
                >
                  <div class="social-icon" v-html="social.icon"></div>
                  <div class="social-glow"></div>
                </a>
              </div>
            </div>
          </div>
          
          <!-- Quick Links -->
          <div class="footer-section links-section">
            <h3 class="footer-title">
              <span class="title-icon">🔗</span>
              Liens rapides
            </h3>
            <ul class="footer-links">
              <li v-for="link in quickLinks" :key="link.name">
                <a :href="link.url" class="footer-link">
                  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                  </svg>
                  <span>{{ link.name }}</span>
                </a>
              </li>
            </ul>
          </div>
          
          <!-- Contact Section -->
          <div class="footer-section contact-section">
            <h3 class="footer-title">
              <span class="title-icon">📞</span>
              Contact
            </h3>
            <ul class="contact-info">
              <li class="contact-item">
                <div class="contact-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                    <circle cx="12" cy="10" r="3"/>
                  </svg>
                </div>
                <div class="contact-text">
                  <strong>Adresse</strong>
                  <span>Abidjan, Côte d'Ivoire</span>
                </div>
              </li>
              
              <li class="contact-item">
                <div class="contact-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
                  </svg>
                </div>
                <div class="contact-text">
                  <strong>Téléphone</strong>
                  <span>+225 07 33 75 42 12</span>
                </div>
              </li>
              
              <li class="contact-item">
                <div class="contact-icon">
                  <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                    <polyline points="22,6 12,13 2,6"/>
                  </svg>
                </div>
                <div class="contact-text">
                  <strong>Email</strong>
                  <span>info@aeemci-ce.ci</span>
                  <span>aeemci@yahoo.fr</span>
                </div>
              </li>
            </ul>
          </div>
          
          <!-- Hours Section -->
          <div class="footer-section hours-section">
            <h3 class="footer-title">
              <span class="title-icon">🕒</span>
              Horaires
            </h3>
            <ul class="opening-hours">
              <li 
                v-for="(hour, index) in openingHours" 
                :key="index"
                class="hours-item"
                :class="{ 'is-today': hour.isToday }"
              >
                <div class="hours-day">
                  <div v-if="hour.isToday" class="today-dot"></div>
                  <span>{{ hour.day }}</span>
                </div>
                <div class="hours-time">{{ hour.time }}</div>
              </li>
            </ul>
            
            <!-- Newsletter -->
            <div class="newsletter-box">
              <h4 class="newsletter-title">Newsletter</h4>
              <p class="newsletter-text">Restez informé de nos actualités</p>
              <form @submit.prevent="subscribeNewsletter" class="newsletter-form">
                <div class="input-group">
                  <input 
                    type="email" 
                    v-model="newsletterEmail"
                    placeholder="votre@email.com" 
                    required 
                    class="newsletter-input"
                  />
                  <button type="submit" class="newsletter-btn">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M5 12h14M12 5l7 7-7 7"/>
                    </svg>
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Footer Bottom -->
      <div class="footer-bottom">
        <div class="footer-bottom-content">
          <div class="copyright">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"/>
              <path d="M15 9a3 3 0 0 0-6 0v6a3 3 0 0 0 6 0"/>
            </svg>
            <span>{{ currentYear }} AEEMCI. Tous droits réservés.</span>
          </div>
          
          <nav class="footer-nav">
            <a 
              v-for="link in legalLinks" 
              :key="link.name"
              :href="link.url" 
              class="footer-nav-link"
            >
              {{ link.name }}
            </a>
          </nav>
          
          <div class="footer-credits">
            <span>Conçu avec</span>
            <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor">
              <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>
            </svg>
            <span>par AEEMCI</span>
          </div>
        </div>
      </div>
      
      <!-- Back to Top Button -->
      <button 
        v-if="showBackToTop"
        @click="scrollToTop" 
        class="back-to-top"
        title="Retour en haut"
      >
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M18 15l-6-6-6 6"/>
        </svg>
      </button>
    </div>
  </footer>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const newsletterEmail = ref('')
const showBackToTop = ref(false)

// Current year
const currentYear = computed(() => new Date().getFullYear())

// Social Links
const socialLinks = ref([
  {
    name: 'Facebook',
    url: 'https://facebook.com/aeemci',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>'
  },
  {
    name: 'Twitter',
    url: 'https://twitter.com/aeemci',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/></svg>'
  },
  {
    name: 'Instagram',
    url: 'https://instagram.com/aeemci',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 0C8.74 0 8.333.015 7.053.072 5.775.132 4.905.333 4.14.63c-.789.306-1.459.717-2.126 1.384S.935 3.35.63 4.14C.333 4.905.131 5.775.072 7.053.012 8.333 0 8.74 0 12s.015 3.667.072 4.947c.06 1.277.261 2.148.558 2.913.306.788.717 1.459 1.384 2.126.667.666 1.336 1.079 2.126 1.384.766.296 1.636.499 2.913.558C8.333 23.988 8.74 24 12 24s3.667-.015 4.947-.072c1.277-.06 2.148-.262 2.913-.558.788-.306 1.459-.718 2.126-1.384.666-.667 1.079-1.335 1.384-2.126.296-.765.499-1.636.558-2.913.06-1.28.072-1.687.072-4.947s-.015-3.667-.072-4.947c-.06-1.277-.262-2.149-.558-2.913-.306-.789-.718-1.459-1.384-2.126C21.319 1.347 20.651.935 19.86.63c-.765-.297-1.636-.499-2.913-.558C15.667.012 15.26 0 12 0zm0 2.16c3.203 0 3.585.016 4.85.071 1.17.055 1.805.249 2.227.415.562.217.96.477 1.382.896.419.42.679.819.896 1.381.164.422.36 1.057.413 2.227.057 1.266.07 1.646.07 4.85s-.015 3.585-.074 4.85c-.061 1.17-.256 1.805-.421 2.227-.224.562-.479.96-.899 1.382-.419.419-.824.679-1.38.896-.42.164-1.065.36-2.235.413-1.274.057-1.649.07-4.859.07-3.211 0-3.586-.015-4.859-.074-1.171-.061-1.816-.256-2.236-.421-.569-.224-.96-.479-1.379-.899-.421-.419-.69-.824-.9-1.38-.165-.42-.359-1.065-.42-2.235-.045-1.26-.061-1.649-.061-4.844 0-3.196.016-3.586.061-4.861.061-1.17.255-1.814.42-2.234.21-.57.479-.96.9-1.381.419-.419.81-.689 1.379-.898.42-.166 1.051-.361 2.221-.421 1.275-.045 1.65-.06 4.859-.06l.045.03zm0 3.678c-3.405 0-6.162 2.76-6.162 6.162 0 3.405 2.76 6.162 6.162 6.162 3.405 0 6.162-2.76 6.162-6.162 0-3.405-2.76-6.162-6.162-6.162zM12 16c-2.21 0-4-1.79-4-4s1.79-4 4-4 4 1.79 4 4-1.79 4-4 4zm7.846-10.405c0 .795-.646 1.44-1.44 1.44-.795 0-1.44-.646-1.44-1.44 0-.794.646-1.439 1.44-1.439.793-.001 1.44.645 1.44 1.439z"/></svg>'
  },
  {
    name: 'YouTube',
    url: 'https://youtube.com/aeemci',
    icon: '<svg viewBox="0 0 24 24" fill="currentColor"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>'
  }
])

// Quick Links
const quickLinks = ref([
  { name: 'Accueil', url: '/' },
  { name: 'Historique', url: '/historique' },
  { name: 'Organes', url: '/organes' },
  { name: 'Formations', url: '/formations' },
  { name: 'Actualités', url: '/actualites' },
  { name: 'Contact', url: '/contact' }
])

// Legal Links
const legalLinks = ref([
  { name: 'Mentions légales', url: '/mentions-legales' },
  { name: 'Politique de confidentialité', url: '/confidentialite' },
  { name: 'CGU', url: '/cgu' }
])

// Opening Hours
const openingHours = ref([
  { day: 'Lundi - Vendredi', time: '08h00 - 20h00', isToday: false },
  { day: 'Samedi', time: '09h00 - 16h00', isToday: false },
  { day: 'Dimanche', time: 'Fermé', isToday: false }
])

// Methods
const subscribeNewsletter = () => {
  if (newsletterEmail.value) {
    alert(`Merci de vous être abonné avec : ${newsletterEmail.value}`)
    newsletterEmail.value = ''
  }
}

const scrollToTop = () => {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  })
}

const handleScroll = () => {
  showBackToTop.value = window.scrollY > 500
}

// Detect current day
const setCurrentDay = () => {
  const today = new Date().getDay()
  
  if (today >= 1 && today <= 5) {
    openingHours.value[0].isToday = true
  } else if (today === 6) {
    openingHours.value[1].isToday = true
  } else {
    openingHours.value[2].isToday = true
  }
}

onMounted(() => {
  setCurrentDay()
  window.addEventListener('scroll', handleScroll)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
/* ===== FOOTER PRINCIPALE ===== */
.footer {
  background: linear-gradient(135deg, #15803d, #166534);
  color: white;
  position: relative;
  overflow: hidden;
}

/* Background Effects */
.footer-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.footer-pattern {
  position: absolute;
  width: 100%;
  height: 100%;
  background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
}

.footer-glow-1,
.footer-glow-2 {
  position: absolute;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  filter: blur(100px);
  opacity: 0.1;
}

.footer-glow-1 {
  top: -300px;
  left: -200px;
  background: radial-gradient(circle, #fbbf24, transparent 70%);
  animation: float-glow 20s ease-in-out infinite;
}

.footer-glow-2 {
  bottom: -300px;
  right: -200px;
  background: radial-gradient(circle, #fb923c, transparent 70%);
  animation: float-glow 25s ease-in-out infinite reverse;
}

@keyframes float-glow {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(50px, -50px); }
}

/* Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1.5rem;
  position: relative;
  z-index: 1;
}

/* Main Footer */
.footer-main {
  padding: 4rem 0 2rem;
}

.footer-content {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1fr;
  gap: 3rem;
  margin-bottom: 3rem;
}

/* Footer Sections */
.footer-section {
  animation: fadeInUp 0.8s ease-out forwards;
  opacity: 0;
}

.footer-section:nth-child(1) { animation-delay: 0.1s; }
.footer-section:nth-child(2) { animation-delay: 0.2s; }
.footer-section:nth-child(3) { animation-delay: 0.3s; }
.footer-section:nth-child(4) { animation-delay: 0.4s; }

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Logo Section */
.footer-logo {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.logo-wrapper {
  position: relative;
  width: 60px;
  height: 60px;
}

.logo-img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  border-radius: 12px;
  position: relative;
  z-index: 2;
  transition: transform 0.3s ease;
}

.footer-logo:hover .logo-img {
  transform: scale(1.1) rotate(5deg);
}

.logo-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(251, 191, 36, 0.4), transparent 70%);
  border-radius: 50%;
  animation: pulse-glow 3s ease-in-out infinite;
}

@keyframes pulse-glow {
  0%, 100% { transform: scale(1); opacity: 0.5; }
  50% { transform: scale(1.2); opacity: 0.8; }
}

.logo-text-wrapper {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.logo-text {
  font-size: 1.75rem;
  font-weight: 900;
  color: white;
  line-height: 1;
}

.logo-tagline {
  font-size: 0.85rem;
  font-weight: 600;
  color: #fbbf24;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.footer-description {
  font-size: 0.95rem;
  line-height: 1.7;
  opacity: 0.9;
  margin-bottom: 2rem;
}

/* Social Links */
.footer-social {
  margin-top: 2rem;
}

.social-title {
  font-size: 1rem;
  font-weight: 700;
  margin-bottom: 1rem;
  color: #fbbf24;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-link {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  color: white;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  overflow: hidden;
}

.social-link:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-4px) rotate(5deg);
}

.social-icon {
  width: 20px;
  height: 20px;
  position: relative;
  z-index: 2;
}

.social-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(251, 191, 36, 0.3), transparent 70%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.social-link:hover .social-glow {
  opacity: 1;
  animation: pulse-glow 1.5s ease-in-out infinite;
}

/* Footer Title */
.footer-title {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.25rem;
  font-weight: 800;
  margin-bottom: 1.5rem;
  position: relative;
  padding-bottom: 1rem;
}

.footer-title::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 50px;
  height: 3px;
  background: linear-gradient(90deg, #fbbf24, #fb923c);
  border-radius: 2px;
}

.title-icon {
  font-size: 1.5rem;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2));
}

/* Links Section */
.footer-links {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.footer-link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  color: white;
  opacity: 0.85;
  font-size: 0.95rem;
  font-weight: 500;
  transition: all 0.3s ease;
  padding: 0.5rem 0;
}

.footer-link:hover {
  opacity: 1;
  transform: translateX(8px);
  color: #fbbf24;
}

.footer-link svg {
  transition: transform 0.3s ease;
  opacity: 0;
}

.footer-link:hover svg {
  opacity: 1;
  transform: translateX(4px);
}

/* Contact Section */
.contact-info {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.contact-item {
  display: flex;
  gap: 1rem;
  transition: all 0.3s ease;
  padding: 0.75rem;
  border-radius: 12px;
}

.contact-item:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(4px);
}

.contact-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 10px;
  color: #fbbf24;
  flex-shrink: 0;
}

.contact-text {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.contact-text strong {
  font-size: 0.85rem;
  font-weight: 700;
  color: #fbbf24;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.contact-text span {
  font-size: 0.9rem;
  opacity: 0.9;
}

/* Hours Section */
.opening-hours {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem 0;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.hours-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 1rem;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
  transition: all 0.3s ease;
  border: 2px solid transparent;
}

.hours-item:hover {
  background: rgba(255, 255, 255, 0.1);
  transform: translateX(4px);
}

.hours-item.is-today {
  background: rgba(251, 191, 36, 0.15);
  border-color: #fbbf24;
}

.hours-day {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-weight: 600;
  font-size: 0.9rem;
}

.today-dot {
  width: 8px;
  height: 8px;
  background: #fbbf24;
  border-radius: 50%;
  animation: pulse-dot 2s ease-in-out infinite;
}

@keyframes pulse-dot {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.4); opacity: 0.7; }
}

.hours-time {
  font-weight: 700;
  color: #fbbf24;
  font-size: 0.9rem;
}

/* Newsletter */
.newsletter-box {
  background: rgba(255, 255, 255, 0.08);
  padding: 1.5rem;
  border-radius: 12px;
  border: 2px solid rgba(255, 255, 255, 0.1);
}

.newsletter-title {
  font-size: 1.1rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
  color: #fbbf24;
}

.newsletter-text {
  font-size: 0.85rem;
  opacity: 0.9;
  margin-bottom: 1rem;
}

.newsletter-form {
  position: relative;
}

.input-group {
  display: flex;
  gap: 0.5rem;
}

.newsletter-input {
  flex: 1;
  padding: 0.75rem 1rem;
  background: rgba(255, 255, 255, 0.1);
  border: 2px solid rgba(255, 255, 255, 0.2);
  border-radius: 10px;
  color: white;
  font-size: 0.9rem;
  transition: all 0.3s ease;
}

.newsletter-input::placeholder {
  color: rgba(255, 255, 255, 0.5);
}

.newsletter-input:focus {
  outline: none;
  background: rgba(255, 255, 255, 0.15);
  border-color: #fbbf24;
}

.newsletter-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  background: linear-gradient(135deg, #fbbf24, #fb923c);
  border: none;
  border-radius: 10px;
  color: white;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.newsletter-btn:hover {
  transform: translateX(4px) scale(1.05);
  box-shadow: 0 8px 20px rgba(251, 146, 60, 0.4);
}

/* Footer Bottom */
.footer-bottom {
  border-top: 2px solid rgba(255, 255, 255, 0.1);
  padding: 2rem 0;
}

.footer-bottom-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
}

.copyright {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  opacity: 0.85;
}

.footer-nav {
  display: flex;
  gap: 2rem;
}

.footer-nav-link {
  color: white;
  opacity: 0.85;
  font-size: 0.9rem;
  font-weight: 500;
  transition: all 0.3s ease;
  position: relative;
}

.footer-nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: #fbbf24;
  transition: width 0.3s ease;
}

.footer-nav-link:hover {
  opacity: 1;
  color: #fbbf24;
}

.footer-nav-link:hover::after {
  width: 100%;
}

.footer-credits {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9rem;
  opacity: 0.85;
}

.footer-credits svg {
  color: #fbbf24;
  animation: heartbeat 1.5s ease-in-out infinite;
}

@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  25% { transform: scale(1.2); }
  50% { transform: scale(1); }
}

/* Back to Top */
.back-to-top {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  width: 56px;
  height: 56px;
  background: linear-gradient(135deg, #fbbf24, #fb923c);
  border: none;
  border-radius: 50%;
  color: white;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(251, 146, 60, 0.4);
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  z-index: 1000;
  animation: fadeInUp 0.5s ease-out;
}

.back-to-top:hover {
  transform: translateY(-4px) scale(1.1);
  box-shadow: 0 12px 30px rgba(251, 146, 60, 0.5);
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .footer-content {
    grid-template-columns: 1fr 1fr;
    gap: 2.5rem;
  }

  .about-section {
    grid-column: 1 / -1;
  }
}

@media (max-width: 768px) {
  .footer-main {
    padding: 3rem 0 1.5rem;
  }

  .footer-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .footer-bottom-content {
    flex-direction: column;
    text-align: center;
  }

  .footer-nav {
    flex-direction: column;
    gap: 1rem;
  }

  .back-to-top {
    bottom: 1rem;
    right: 1rem;
    width: 48px;
    height: 48px;
  }
}

@media (max-width: 480px) {
  .container {
    padding: 0 1rem;
  }

  .logo-text {
    font-size: 1.5rem;
  }

  .social-links {
    justify-content: center;
  }
}

/* Accessibility */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>