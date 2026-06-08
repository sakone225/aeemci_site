<template>
  <!-- Popup -->
  <transition name="popup-fade">
    <div v-if="showPopup" class="popup-overlay" @click="closePopup">
      <div class="popup-container" @click.stop>
        <button class="popup-close" @click="closePopup" aria-label="Fermer">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
        <div class="popup-content">
          <a href="http://militant.aeemci-ce.ci/cima" target="_blank">
            <img 
              src="https://www.aeemci-ce.ci/affiche_rupture.jpeg" 
              alt="Publicité AEEMCI" 
              class="popup-image"
            />
          </a>
        </div>
      </div>
    </div>
  </transition>

  <!-- Hero Section -->
  <section class="hero">
    <!-- Background avec parallax -->
    <div 
      class="hero-background" 
      :style="{ 
        backgroundImage: `url(${currentSlide.backgroundImage})`,
        transform: `translate(${parallaxX}px, ${parallaxY}px) scale(1.1)`
      }"
    ></div>
    
    <!-- Overlay gradient animé -->
    <div class="hero-overlay"></div>
    
    <!-- Éléments décoratifs -->
    <div class="decorative-elements">
      <div class="bubble bubble-1"></div>
      <div class="bubble bubble-2"></div>
      <div class="bubble bubble-3"></div>
    </div>

    <!-- Contenu -->
    <div class="container">
      <transition name="fade" mode="out-in">
        <div class="hero-content" :key="currentSlideIndex">
          <!-- Section Gauche -->
          <div class="hero-left">
            <h1 class="hero-title">
              <span class="title-line-1">{{ titleLine1 }}</span>
              <br>
              <span class="title-line-2">{{ titleLine2 }}</span>
            </h1>
            
            <div class="hero-quote">
              <div class="quote-border"></div>
              <p class="hero-subtitle">{{ currentSlide.subtitle }}</p>
              <p class="hero-citation">— {{ currentSlide.citation }}</p>
            </div>

            <div class="hero-actions">
              <a href="/carte_membre">
                <button class="btn btn-primary">
                  <span>{{ currentSlide.primaryButton }}</span>
                  <div class="btn-shine"></div>
                </button>
              </a>
              <a href="/inscription_rupture">
                <button class="btn btn-secondary">
                  {{ currentSlide.secondaryButton }}
                </button>
              </a>
            </div>
          </div>
          
          <!-- Section Droite - Stats -->
          <div class="hero-right">
            <div class="hero-stats">
              <div 
                v-for="(stat, index) in currentSlide.stats" 
                :key="index" 
                :class="['stat', { 'stat-anniversary': stat.isSpecial }]"
                :style="{ animationDelay: `${index * 100}ms` }"
              >
                <div class="stat-shine"></div>
                <div v-if="stat.isSpecial" class="stat-badge">
                  <div class="badge-ping"></div>
                  <div class="badge-dot"></div>
                </div>
                <span class="stat-number">{{ stat.number }}</span>
                <span class="stat-label">{{ stat.label }}</span>
              </div>
            </div>
            
            <h2 class="hero-bottom-title">
              {{ currentSlide.bottomTitle }}
            </h2>
          </div>
        </div>
      </transition>
    </div>
  </section>
</template>

<script>
import { ref, computed, onMounted, onUnmounted } from 'vue'

export default {
  name: 'AEEMCIHeroBanner',
  setup() {
    const currentSlideIndex = ref(0)
    const showPopup = ref(false)
    const mousePosition = ref({ x: 0, y: 0 })

    const slides = ref([
      {
        backgroundImage: "https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758303617/aeemci_photo_1758303614009_ban3.jpg.jpg",
        title: "PLATEFORME DIGITALE DE L'AEEMCI",
        subtitle: `"L'AEEMCI est une structure islamique en Côte d'Ivoire, qui contribue à la formation religieuse et managériale des élèves et étudiants musulmans, pour l'émergence d'une élite musulmane consciente des valeurs républicaines et de sa responsabilité communautaire."`,
        citation: "Charte de l'AEEMCI",
        primaryButton: "Demander une carte de membre",
        secondaryButton: "Je participe à la Rupture du Samedi 07 Mars",
        bottomTitle: "AEEMCI, pour une identité islamique !",
        stats: [
          { number: "50", label: "Ans d'existence", isSpecial: true },
          { number: "30,000+", label: "Membres actifs" },
          { number: "1000+", label: "Sections" },
          { number: "500+", label: "Sous-comités" },
          { number: "34", label: "Secrétariats Régionaux" },
          { number: "100+", label: "Activités sociales" }
        ]
      }
    ])

    const currentSlide = computed(() => slides.value[currentSlideIndex.value])
    
    const titleLine1 = computed(() => {
      const words = currentSlide.value.title.split(' ')
      return words.slice(0, 2).join(' ')
    })
    
    const titleLine2 = computed(() => {
      const words = currentSlide.value.title.split(' ')
      return words.slice(2).join(' ')
    })

    const parallaxX = computed(() => {
      return (mousePosition.value.x - window.innerWidth / 2) / 50
    })

    const parallaxY = computed(() => {
      return (mousePosition.value.y - window.innerHeight / 2) / 50
    })

    const handleMouseMove = (e) => {
      mousePosition.value = { x: e.clientX, y: e.clientY }
    }

    const closePopup = () => {
      showPopup.value = false
      localStorage.setItem('aeemci_popup_shown', 'true')
    }

    const checkFirstVisit = () => {
      const hasSeenPopup = localStorage.getItem('aeemci_popup_shown')
      if (!hasSeenPopup) {
        setTimeout(() => {
          showPopup.value = true
        }, 1000)
      }
    }

    onMounted(() => {
      checkFirstVisit()
      window.addEventListener('mousemove', handleMouseMove)
    })

    onUnmounted(() => {
      window.removeEventListener('mousemove', handleMouseMove)
    })

    return {
      currentSlideIndex,
      currentSlide,
      showPopup,
      closePopup,
      parallaxX,
      parallaxY,
      titleLine1,
      titleLine2
    }
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Zain:wght@200;300;400;700;800;900&display=swap');

/* ===== POPUP STYLES ===== */
.popup-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
  backdrop-filter: blur(8px);
}

.popup-container {
  position: relative;
  max-width: 90%;
  max-height: 90vh;
  background: white;
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 25px 80px rgba(0, 0, 0, 0.4);
}

.popup-image {
  display: block;
  width: 100%;
  height: auto;
  max-height: 90vh;
  object-fit: contain;
}

.popup-close {
  position: absolute;
  top: 20px;
  right: 20px;
  width: 48px;
  height: 48px;
  background: #ef4444;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  box-shadow: 0 4px 20px rgba(239, 68, 68, 0.4);
}

.popup-close:hover {
  background: white;
  transform: rotate(90deg) scale(1.15);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.3);
}

.popup-close svg {
  color: white;
  transition: color 0.3s;
}

.popup-close:hover svg {
  color: #ef4444;
}

.popup-fade-enter-active,
.popup-fade-leave-active {
  transition: opacity 0.3s ease;
}

.popup-fade-enter-from,
.popup-fade-leave-to {
  opacity: 0;
}

.popup-fade-enter-active .popup-container {
  animation: popupSlideIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}

@keyframes popupSlideIn {
  from {
    opacity: 0;
    transform: scale(0.8) translateY(-30px);
  }
  to {
    opacity: 1;
    transform: scale(1) translateY(0);
  }
}

/* ===== HERO SECTION ===== */
.hero {
  position: relative;
  min-height: 100vh;
  color: white;
  padding: 5rem 0;
  overflow: hidden;
  background: linear-gradient(135deg, #047857, #065f46, #064e3b);
}

.hero-background {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  z-index: 1;
  transition: transform 0.3s ease-out;
}

.hero-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(0,0,0,0.7), rgba(4,120,87,0.6), rgba(0,0,0,0.7));
  z-index: 2;
}

/* Éléments décoratifs */
.decorative-elements {
  position: fixed;
  inset: 0;
  z-index: 3;
  pointer-events: none;
  overflow: hidden;
}

.bubble {
  position: absolute;
  border-radius: 50%;
  filter: blur(60px);
  opacity: 0.3;
}

.bubble-1 {
  top: 10%;
  left: 5%;
  width: 300px;
  height: 300px;
  background: rgba(251, 146, 60, 0.4);
  animation: float 6s ease-in-out infinite;
}

.bubble-2 {
  bottom: 10%;
  right: 5%;
  width: 400px;
  height: 400px;
  background: rgba(16, 185, 129, 0.4);
  animation: floatDelay 8s ease-in-out infinite;
}

.bubble-3 {
  top: 50%;
  left: 40%;
  width: 250px;
  height: 250px;
  background: rgba(234, 179, 8, 0.3);
  animation: pulse 4s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-30px); }
}

@keyframes floatDelay {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-40px); }
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.3; }
  50% { transform: scale(1.2); opacity: 0.5; }
}

/* Container */
.container {
  position: relative;
  z-index: 10;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
}

.hero-content {
  display: flex;
  align-items: center;
  gap: 4rem;
  animation: fadeIn 1s ease-out;
}

/* ===== SECTION GAUCHE ===== */
.hero-left {
  flex: 1;
  animation: slideInLeft 0.8s ease-out;
}

.hero-title {
  font-family: "Zain", sans-serif;
  font-size: 4.5rem;
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 2rem;
}

.title-line-1,
.title-line-2 {
  display: inline-block;
  background: linear-gradient(135deg, #fb923c, #fbbf24, #fb923c);
  background-size: 200% 100%;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: shimmer 3s linear infinite;
}

@keyframes shimmer {
  0% { background-position: 200% center; }
  100% { background-position: -200% center; }
}

.hero-quote {
  position: relative;
  padding-left: 2rem;
  margin-bottom: 2.5rem;
}

.quote-border {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 4px;
  background: linear-gradient(to bottom, #fb923c, #fbbf24);
  border-radius: 2px;
}

.hero-subtitle {
  font-size: 1.25rem;
  line-height: 1.8;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 0.75rem;
}

.hero-citation {
  font-size: 1rem;
  font-style: italic;
  color: #fbbf24;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  max-width: 600px;
}

.hero-actions a {
  flex: 1;
  min-width: 250px;
}

.btn {
  position: relative;
  width: 100%;
  padding: 1.25rem 2rem;
  font-size: 1.1rem;
  font-weight: 700;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.btn-primary {
  background: linear-gradient(135deg, #fb923c, #fbbf24);
  color: white;
  box-shadow: 0 8px 25px rgba(251, 146, 60, 0.4);
}

.btn-primary:hover {
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 15px 40px rgba(251, 146, 60, 0.6);
}

.btn-shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
  transition: left 0.6s;
}

.btn-primary:hover .btn-shine {
  left: 100%;
}

.btn-secondary {
  background: transparent;
  color: white;
  border: 2px solid white;
}

.btn-secondary:hover {
  background: white;
  color: #047857;
  transform: translateY(-4px) scale(1.05);
  box-shadow: 0 15px 40px rgba(255, 255, 255, 0.3);
}

/* ===== SECTION DROITE - STATS ===== */
.hero-right {
  flex: 1;
  animation: slideInRight 0.8s ease-out;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-bottom: 3rem;
}

.stat {
  position: relative;
  text-align: center;
  padding: 2rem 1.5rem;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  overflow: hidden;
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation: fadeInUp 0.6s ease-out forwards;
  opacity: 0;
  cursor: pointer;
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.stat:hover {
  transform: translateY(-8px) rotate(-2deg) scale(1.05);
  background: rgba(255, 255, 255, 0.15);
}

.stat-anniversary {
  background: linear-gradient(135deg, #fb923c, #fbbf24);
  box-shadow: 0 10px 40px rgba(251, 146, 60, 0.5);
}

.stat-anniversary:hover {
  box-shadow: 0 15px 50px rgba(251, 146, 60, 0.7);
}

.stat-shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent);
  transition: left 1s;
}

.stat:hover .stat-shine {
  left: 100%;
}

.stat-badge {
  position: absolute;
  top: 12px;
  right: 12px;
}

.badge-ping {
  position: absolute;
  width: 12px;
  height: 12px;
  background: white;
  border-radius: 50%;
  animation: ping 2s cubic-bezier(0, 0, 0.2, 1) infinite;
}

.badge-dot {
  position: relative;
  width: 12px;
  height: 12px;
  background: white;
  border-radius: 50%;
}

@keyframes ping {
  75%, 100% {
    transform: scale(2);
    opacity: 0;
  }
}

.stat-number {
  display: block;
  font-size: 2.5rem;
  font-weight: 900;
  margin-bottom: 0.5rem;
  color: #d1fae5;
}

.stat-anniversary .stat-number {
  color: white;
}

.stat-label {
  display: block;
  font-size: 1rem;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.9);
}

.stat-anniversary .stat-label {
  color: white;
}

.hero-bottom-title {
  font-family: "Zain", sans-serif;
  font-size: 2.5rem;
  font-weight: 900;
  text-align: center;
  color: white;
  animation: pulse 2s ease-in-out infinite;
}

/* ===== TRANSITIONS ===== */
.fade-enter-active,
.fade-leave-active {
  transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-enter-from {
  opacity: 0;
  transform: translateY(30px);
}

.fade-leave-to {
  opacity: 0;
  transform: translateY(-30px);
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-100px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(100px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .hero-content {
    flex-direction: column;
    gap: 3rem;
  }

  .hero-title {
    font-size: 3.5rem;
  }

  .hero-stats {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 3rem 0;
  }

  .hero-title {
    font-size: 2.5rem;
  }

  .hero-subtitle {
    font-size: 1.1rem;
  }

  .hero-actions {
    flex-direction: column;
  }

  .hero-actions a {
    width: 100%;
  }

  .hero-stats {
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }

  .stat {
    padding: 1.5rem 1rem;
  }

  .stat-number {
    font-size: 2rem;
  }

  .hero-bottom-title {
    font-size: 2rem;
  }

  .bubble-1,
  .bubble-2 {
    width: 200px;
    height: 200px;
  }
}

@media (max-width: 480px) {
  .hero-title {
    font-size: 2rem;
  }

  .hero-subtitle {
    font-size: 1rem;
  }

  .btn {
    padding: 1rem 1.5rem;
    font-size: 1rem;
  }

  .hero-stats {
    grid-template-columns: repeat(2, 1fr);
    gap: 0.75rem;
  }

  .stat {
    padding: 1.25rem 0.75rem;
  }

  .stat-number {
    font-size: 1.75rem;
  }

  .stat-label {
    font-size: 0.85rem;
  }

  .hero-bottom-title {
    font-size: 1.5rem;
  }
}
</style>