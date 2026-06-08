<template>
  <div class="body-wrapper">
    <!-- Marquee Section with improved design -->
    <div class="marquee-section">
      <div class="marquee-container">
        <div class="marquee-glow"></div>
        <div class="marquee-header">
          <div class="header-gradient"></div>
        </div>
        
        <div class="marquee" aria-label="Annonces défilantes">
          <div class="marquee-badge">
            <span class="badge-icon">📢</span>
            <span class="badge-text">Annonces</span>
          </div>
          
          <div class="marquee-content">
            <div class="marquee-track" :class="{ paused: isPaused }">
              <span class="marquee-item" v-for="(msg, index) in duplicatedMessages" :key="`${index}-${msg}`">
                <span class="item-dot"></span>
                {{ msg }}
              </span>
            </div>
          </div>

          <button 
            class="marquee-toggle" 
            @click="toggleMarquee"
            :aria-label="isPaused ? 'Reprendre le défilement' : 'Mettre en pause'"
          >
            <svg v-if="isPaused" width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
              <path d="M8 5v14l11-7z"/>
            </svg>
            <svg v-else width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
              <path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/>
            </svg>
          </button>

          <div class="marquee-time">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"/>
              <polyline points="12 6 12 12 16 14"/>
            </svg>
            <span>{{ currentTime }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- Quick Navigation -->
    <div class="quick-nav-section">
      <div class="container">
        <div class="quick-nav-header">
          <h2 class="section-title">
            <span class="title-icon">⚡</span>
            Accès rapide
          </h2>
          <div class="title-underline"></div>
        </div>
        
        <div class="quick-nav-grid">
          <button
            v-for="(item, index) in navigationItems"
            :key="item.id"
            :class="['nav-card', { active: activeNavItem === item.id }]"
            @click="handleNavItem(item.id, item.link)"
            :style="{ animationDelay: `${index * 100}ms` }"
          >
            <div class="card-glow"></div>
            <div class="card-icon">
              <span>{{ item.icon }}</span>
              <div class="icon-shine"></div>
            </div>
            <span class="card-label">{{ item.name }}</span>
            <div class="card-arrow">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
            </div>
          </button>
        </div>
      </div>
    </div>

    <!-- Main Content Area -->
    <main class="main-content">
      <div class="container">
        <div class="content-wrapper">
          <!-- Main Column -->
          <div class="main-column">
            <NewsSection />
            <ProgramsSection />
            <FormationsSection />
            <LibrarySection />
            <IdentitySection />
          </div>

          <!-- Sidebar -->
          <AppSidebar />
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'

import NewsSection from '../accueil/NewsSection.vue'
import ProgramsSection from '../accueil/ProgramsSection.vue'
import FormationsSection from '../accueil/FormationsSection.vue'
import LibrarySection from '../accueil/LibrarySection.vue'
import IdentitySection from '../accueil/IdentitySection.vue'
import AppSidebar from '../accueil/AppSidebar.vue'

const router = useRouter()

// Marquee
const isPaused = ref(false)
const messages = ref([
  'AEEMCI, pour une identité islamique !',
  '50 ans d\'excellence et d\'engagement',
  'Rejoignez-nous pour faire la différence'
])

const duplicatedMessages = computed(() => {
  return [...messages.value, ...messages.value, ...messages.value]
})

const toggleMarquee = () => {
  isPaused.value = !isPaused.value
}

// Time
const currentTime = ref('')
let timeInterval

const updateTime = () => {
  const now = new Date()
  currentTime.value = now.toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })
}

// Navigation
const navigationItems = ref([
  { id: 'espace_organe', name: 'Espace organes', icon: '🏛️', link: '/organes' },
  { id: 'carte_membre', name: 'Carte de membre', icon: '🪪', link: '/carte_membre' },
  { id: 'admissions', name: 'Nouveaux bacheliers', icon: '🎓', link: '/admissions' },
  { id: 'stages', name: 'Stage / Emploi / Bourse', icon: '💼', link: '/opportunites' },
  { id: 'evenements', name: 'Événements', icon: '📅', link: '/evenements' }
])

const activeNavItem = ref('accueil')

const handleNavItem = (id, link) => {
  activeNavItem.value = id
  if (link) router.push(link)
}

onMounted(() => {
  updateTime()
  timeInterval = setInterval(updateTime, 1000)
})

onUnmounted(() => {
  if (timeInterval) clearInterval(timeInterval)
})
</script>

<style scoped>
/* ===== GLOBAL STYLES ===== */
.body-wrapper {
  background: linear-gradient(135deg, #f0fdf4 0%, #f9fafb 100%);
  min-height: 100vh;
}

.container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
}

/* ===== MARQUEE SECTION ===== */
.marquee-section {
  position: relative;
  padding: 2rem 0 1rem;
  overflow: hidden;
}

.marquee-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 2rem;
  position: relative;
}

.marquee-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80%;
  height: 150%;
  background: radial-gradient(ellipse at center, rgba(1, 132, 4, 0.1) 0%, transparent 70%);
  pointer-events: none;
  filter: blur(40px);
  z-index: 0;
}

.marquee-header {
  height: 4px;
  background: linear-gradient(90deg, #018404, #fb923c, #fbbf24, #018404);
  background-size: 200% 100%;
  border-radius: 4px 4px 0 0;
  animation: gradientMove 3s ease infinite;
  position: relative;
  overflow: hidden;
}

@keyframes gradientMove {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.header-gradient {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  animation: shine 2s ease-in-out infinite;
}

@keyframes shine {
  0% { left: -100%; }
  100% { left: 100%; }
}

.marquee {
  display: flex;
  align-items: center;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.98);
  backdrop-filter: blur(20px);
  border-radius: 0 0 16px 16px;
  padding: 1rem 1.5rem;
  box-shadow: 
    0 10px 40px rgba(0, 0, 0, 0.08),
    0 4px 12px rgba(1, 132, 4, 0.1);
  border: 1px solid rgba(1, 132, 4, 0.15);
  border-top: none;
  position: relative;
  overflow: hidden;
  transition: all 0.4s ease;
}

.marquee:hover {
  box-shadow: 
    0 15px 50px rgba(0, 0, 0, 0.12),
    0 8px 20px rgba(1, 132, 4, 0.15);
  transform: translateY(-2px);
}

.marquee::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(1, 132, 4, 0.3), transparent);
}

.marquee-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 10px;
  font-weight: 700;
  font-size: 0.9rem;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
}

.marquee-badge::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  animation: badgeShine 3s ease-in-out infinite;
}

@keyframes badgeShine {
  0% { left: -100%; }
  50% { left: 100%; }
  100% { left: 100%; }
}

.badge-icon {
  font-size: 1.2rem;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-4px); }
}

.badge-text {
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.marquee-content {
  flex: 1;
  overflow: hidden;
  position: relative;
  mask-image: linear-gradient(to right, transparent, black 60px, black calc(100% - 60px), transparent);
}

.marquee-track {
  display: flex;
  gap: 80px;
  animation: scroll-left 50s linear infinite;
  will-change: transform;
}

.marquee-track.paused {
  animation-play-state: paused;
}

.marquee-item {
  white-space: nowrap;
  font-weight: 700;
  font-size: 1rem;
  color: #1a1a1a;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  position: relative;
}

.item-dot {
  width: 8px;
  height: 8px;
  background: linear-gradient(135deg, #fb923c, #fbbf24);
  border-radius: 50%;
  flex-shrink: 0;
  box-shadow: 0 0 8px rgba(251, 146, 60, 0.5);
  animation: pulse 2s ease-in-out infinite;
}

@keyframes scroll-left {
  0% { transform: translateX(0); }
  100% { transform: translateX(-33.333%); }
}

.marquee-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  background: linear-gradient(135deg, #f8fafc, #e2e8f0);
  border: 2px solid rgba(1, 132, 4, 0.2);
  border-radius: 12px;
  cursor: pointer;
  color: #018404;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  flex-shrink: 0;
  position: relative;
  overflow: hidden;
}

.marquee-toggle::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 0;
  height: 0;
  background: rgba(1, 132, 4, 0.1);
  border-radius: 50%;
  transition: width 0.4s, height 0.4s;
}

.marquee-toggle:hover::before {
  width: 100px;
  height: 100px;
}

.marquee-toggle:hover {
  background: linear-gradient(135deg, #018404, #016a03);
  border-color: #018404;
  color: white;
  transform: translateY(-2px) rotate(5deg);
  box-shadow: 0 6px 20px rgba(1, 132, 4, 0.3);
}

.marquee-toggle:active {
  transform: translateY(0) rotate(0deg);
}

.marquee-time {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, rgba(251, 146, 60, 0.1), rgba(251, 191, 36, 0.1));
  color: #fb923c;
  padding: 0.5rem 1rem;
  border-radius: 10px;
  font-weight: 700;
  font-size: 0.95rem;
  border: 1px solid rgba(251, 146, 60, 0.2);
  flex-shrink: 0;
}

.marquee-time svg {
  animation: rotate 4s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* ===== QUICK NAVIGATION ===== */
.quick-nav-section {
  padding: 3rem 0;
  position: relative;
}

.quick-nav-header {
  text-align: center;
  margin-bottom: 2.5rem;
  animation: fadeInDown 0.6s ease-out;
}

@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.section-title {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 2.5rem;
  font-weight: 900;
  background: linear-gradient(135deg, #018404, #fb923c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 1rem;
}

.title-icon {
  font-size: 2rem;
  animation: pulse 2s ease-in-out infinite;
}

.title-underline {
  width: 120px;
  height: 4px;
  background: linear-gradient(90deg, #018404, #fb923c, #fbbf24);
  border-radius: 2px;
  margin: 0 auto;
  animation: expandWidth 0.8s ease-out;
}

@keyframes expandWidth {
  from { width: 0; }
  to { width: 120px; }
}

.quick-nav-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.nav-card {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  padding: 2rem 1.5rem;
  background: white;
  border: 2px solid rgba(1, 132, 4, 0.15);
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  overflow: hidden;
  animation: fadeInUp 0.6s ease-out forwards;
  opacity: 0;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.nav-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(1, 132, 4, 0.05), transparent);
  transition: left 0.6s;
}

.nav-card:hover::before {
  left: 100%;
}

.nav-card:hover {
  transform: translateY(-8px) scale(1.02);
  border-color: #018404;
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.2);
}

.nav-card.active {
  background: linear-gradient(135deg, #018404, #016a03);
  border-color: #018404;
  color: white;
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.3);
}

.card-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 0;
  height: 0;
  background: radial-gradient(circle, rgba(251, 146, 60, 0.2), transparent);
  border-radius: 50%;
  transition: all 0.5s ease;
  opacity: 0;
}

.nav-card:hover .card-glow {
  width: 200%;
  height: 200%;
  opacity: 1;
}

.card-icon {
  position: relative;
  width: 70px;
  height: 70px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), rgba(251, 146, 60, 0.1));
  border-radius: 50%;
  font-size: 2rem;
  transition: all 0.4s ease;
  overflow: hidden;
}

.nav-card:hover .card-icon {
  transform: scale(1.15) rotate(10deg);
  background: linear-gradient(135deg, #fb923c, #fbbf24);
}

.nav-card.active .card-icon {
  background: rgba(255, 255, 255, 0.2);
  transform: scale(1.1);
}

.icon-shine {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transform: rotate(45deg);
  animation: iconShine 3s ease-in-out infinite;
}

@keyframes iconShine {
  0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
  100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
}

.card-label {
  font-weight: 700;
  font-size: 1.1rem;
  text-align: center;
  color: #1a1a1a;
  transition: color 0.3s;
}

.nav-card:hover .card-label {
  color: #018404;
}

.nav-card.active .card-label {
  color: white;
}

.card-arrow {
  opacity: 0;
  transform: translateX(-10px);
  transition: all 0.3s ease;
  color: #018404;
}

.nav-card:hover .card-arrow {
  opacity: 1;
  transform: translateX(0);
}

.nav-card.active .card-arrow {
  opacity: 1;
  color: white;
  animation: arrowBounce 1s ease-in-out infinite;
}

@keyframes arrowBounce {
  0%, 100% { transform: translateX(0); }
  50% { transform: translateX(5px); }
}

/* ===== MAIN CONTENT ===== */
.main-content {
  padding: 2rem 0 4rem;
}

.content-wrapper {
  display: flex;
  gap: 2rem;
}

.main-column {
  flex: 1;
  min-width: 0;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .quick-nav-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1.25rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
}

@media (max-width: 768px) {
  .container {
    padding: 0 1rem;
  }

  .marquee-section {
    padding: 1.5rem 0 0.75rem;
  }

  .marquee {
    padding: 0.75rem 1rem;
    gap: 0.75rem;
  }

  .marquee-badge {
    padding: 0.4rem 0.75rem;
    font-size: 0.8rem;
  }

  .badge-text {
    display: none;
  }

  .marquee-item {
    font-size: 0.9rem;
  }

  .marquee-toggle,
  .marquee-time {
    width: 38px;
    height: 38px;
    padding: 0.4rem;
  }

  .marquee-time span {
    display: none;
  }

  .quick-nav-section {
    padding: 2rem 0;
  }

  .section-title {
    font-size: 1.75rem;
  }

  .quick-nav-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
  }

  .nav-card {
    padding: 1.5rem 1rem;
  }

  .card-icon {
    width: 60px;
    height: 60px;
    font-size: 1.75rem;
  }

  .card-label {
    font-size: 1rem;
  }

  .content-wrapper {
    flex-direction: column;
    gap: 1.5rem;
  }
}

@media (max-width: 480px) {
  .marquee {
    padding: 0.6rem 0.75rem;
  }

  .marquee-badge {
    padding: 0.35rem 0.6rem;
  }

  .badge-icon {
    font-size: 1rem;
  }

  .marquee-toggle,
  .marquee-time {
    width: 36px;
    height: 36px;
  }

  .section-title {
    font-size: 1.5rem;
  }

  .quick-nav-grid {
    grid-template-columns: 1fr;
  }

  .nav-card {
    padding: 1.25rem 1rem;
  }
}

/* Accessibility */
@media (prefers-reduced-motion: reduce) {
  .marquee-track {
    animation-duration: 100s;
  }
  
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
</style>