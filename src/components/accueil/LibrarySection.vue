<template>
  <section class="bibliotheque">
    <!-- Section Header moderne -->
    <div class="section-header">
      <div class="header-content">
        <div class="title-wrapper">
          <span class="title-icon">📚</span>
          <h2 class="section-title">
            <span class="highlight">B</span>ibliothèque
          </h2>
        </div>
        <div class="title-underline">
          <div class="underline-glow"></div>
        </div>
      </div>
      <div class="header-badge">
        <span class="badge-count">1200+</span>
        <span class="badge-text">ressources</span>
      </div>
    </div>

    <!-- Intro description -->
    <div class="bibliotheque-intro">
      <p class="intro-text">
        Notre bibliothèque offre une vaste collection de livres, articles et ressources numériques 
        sur l'islam, l'éducation et le développement personnel.
      </p>
    </div>

    <!-- Stats Section avec animation -->
    <div class="bibliotheque-stats">
      <div 
        class="stat-card"
        v-for="(stat, index) in stats"
        :key="stat.id"
        :style="{ animationDelay: `${index * 0.15}s` }"
      >
        <div class="stat-icon">{{ stat.icon }}</div>
        <div class="stat-content">
          <div class="stat-number" :data-count="stat.count">0</div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
        <div class="stat-glow"></div>
      </div>
    </div>

    <!-- Horaires et Catalogue -->
    <div class="info-grid">
      <!-- Horaires d'ouverture -->
      <div class="info-card schedule-card">
        <div class="card-header">
          <div class="card-icon">🕒</div>
          <h3 class="card-title">Horaires d'ouverture</h3>
        </div>
        <div class="schedule-list">
          <div 
            class="schedule-item"
            v-for="(schedule, index) in schedules"
            :key="index"
            :class="{ 'is-today': schedule.isToday }"
          >
            <span class="schedule-day">{{ schedule.day }}</span>
            <div class="schedule-dots"></div>
            <span class="schedule-time">{{ schedule.time }}</span>
          </div>
        </div>
        <div class="card-decoration"></div>
      </div>

      <!-- Accès catalogue -->
      <div class="info-card catalog-card">
        <div class="card-header">
          <div class="card-icon">🔍</div>
          <h3 class="card-title">Catalogue en ligne</h3>
        </div>
        <p class="catalog-description">
          Explorez notre collection complète de ressources islamiques et académiques disponibles en ligne.
        </p>
        <div class="catalog-features">
          <div class="feature-item">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="20 6 9 17 4 12"/>
            </svg>
            <span>Recherche avancée</span>
          </div>
          <div class="feature-item">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="20 6 9 17 4 12"/>
            </svg>
            <span>Réservation en ligne</span>
          </div>
          <div class="feature-item">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="20 6 9 17 4 12"/>
            </svg>
            <span>E-books téléchargeables</span>
          </div>
        </div>
        <a href="#" class="btn btn-catalog">
          <span>Accéder au catalogue</span>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
          <div class="btn-shine"></div>
        </a>
        <div class="card-decoration"></div>
      </div>
    </div>

    <!-- Livres recommandés -->
    <div class="recommended-section">
      <div class="recommended-header">
        <div class="header-left">
          <h3 class="recommended-title">Livres recommandés</h3>
          <p class="recommended-subtitle">Découvrez notre sélection du moment</p>
        </div>
        <div class="header-line"></div>
      </div>

      <div class="books-carousel">
        <div 
          class="book-card"
          v-for="(book, index) in recommendedBooks"
          :key="book.id"
          :style="{ animationDelay: `${index * 0.1}s` }"
        >
          <div class="book-cover-wrapper">
            <div class="book-badge">Populaire</div>
            <div class="book-cover">
              <img :src="book.cover" :alt="book.title" />
              <div class="cover-overlay">
                <button class="btn-view" @click="viewBook(book.id)">
                  <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>
                    <circle cx="12" cy="12" r="3"/>
                  </svg>
                </button>
              </div>
            </div>
          </div>
          
          <div class="book-info">
            <h4 class="book-title">{{ book.title }}</h4>
            <p class="book-author" v-if="book.author">{{ book.author }}</p>
            <p class="book-description">{{ book.description }}</p>
            
            <div class="book-footer">
              <div class="book-status" :class="book.available ? 'available' : 'unavailable'">
                <div class="status-dot"></div>
                <span>{{ book.available ? 'Disponible' : 'Emprunté' }}</span>
              </div>
              <button class="btn-reserve" :disabled="!book.available">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- View All Button -->
    <div class="view-all-section">
      <a href="/bibliotheque" class="btn btn-view-all">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/>
          <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>
        </svg>
        <span>Explorer toute la bibliothèque</span>
        <div class="btn-arrow">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
        </div>
      </a>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// Stats
const stats = ref([
  {
    id: 1,
    icon: '📖',
    count: 1000,
    label: 'Livres physiques'
  },
  {
    id: 2,
    icon: '💻',
    count: 100,
    label: 'E-books'
  },
  {
    id: 3,
    icon: '📄',
    count: 100,
    label: 'Articles & Revues'
  }
])

// Horaires
const schedules = ref([
  { day: 'Lundi - Vendredi', time: '09h00 - 20h00', isToday: false },
  { day: 'Samedi', time: '09h00 - 18h00', isToday: false },
  { day: 'Dimanche', time: 'Fermé', isToday: false }
])

// Livres recommandés
const recommendedBooks = ref([
  {
    id: 1,
    title: 'Les Grands Péchés',
    author: 'Imam Adh-Dhahabi',
    description: 'Un guide essentiel sur les grands péchés en Islam et comment les éviter.',
    cover: 'https://www.iqrashop.com/images/grands-peches-0910.jpg',
    available: true
  },
  {
    id: 2,
    title: 'Afrique et Développement',
    author: 'Collectif',
    description: 'Perspectives sur le développement économique et social en Afrique.',
    cover: 'https://reseau-mirabel.info/images/titres-couvertures/000001866.png',
    available: true
  },
  {
    id: 3,
    title: 'La Vie du Prophète',
    author: 'Ibn Hisham',
    description: 'Biographie authentique du Prophète Muhammad (paix et bénédictions sur lui).',
    cover: 'https://m.media-amazon.com/images/I/81b+OWVO92L._UF1000,1000_QL80_.jpg',
    available: false
  }
])

// Animation des compteurs
const animateCounters = () => {
  const counters = document.querySelectorAll('.stat-number')
  
  counters.forEach(counter => {
    const target = parseInt(counter.getAttribute('data-count'))
    const duration = 2000
    const step = target / (duration / 16)
    let current = 0
    
    const updateCounter = () => {
      current += step
      if (current < target) {
        counter.textContent = Math.ceil(current)
        requestAnimationFrame(updateCounter)
      } else {
        counter.textContent = target + '+'
      }
    }
    
    updateCounter()
  })
}

// Fonction pour voir un livre
const viewBook = (bookId) => {
  console.log('Viewing book:', bookId)
  // Implémenter la logique de visualisation
}

// Détecter le jour actuel
const setTodaySchedule = () => {
  const today = new Date().getDay() // 0 = Dimanche, 6 = Samedi
  
  if (today >= 1 && today <= 5) {
    schedules.value[0].isToday = true
  } else if (today === 6) {
    schedules.value[1].isToday = true
  } else {
    schedules.value[2].isToday = true
  }
}

onMounted(() => {
  setTodaySchedule()
  
  // Observer pour l'animation des compteurs
  if ('IntersectionObserver' in window) {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting && entry.target.classList.contains('bibliotheque-stats')) {
          animateCounters()
          observer.unobserve(entry.target)
        }
      })
    }, { threshold: 0.1 })
    
    const statsElement = document.querySelector('.bibliotheque-stats')
    if (statsElement) {
      observer.observe(statsElement)
    }
  } else {
    animateCounters()
  }
})
</script>

<style scoped>
/* ===== SECTION PRINCIPALE ===== */
.bibliotheque {
  margin-bottom: 3rem;
  background: white;
  border-radius: 24px;
  padding: 2.5rem;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(1, 132, 4, 0.05);
  border: 1px solid rgba(1, 132, 4, 0.1);
  position: relative;
  overflow: hidden;
  animation: fadeInUp 0.6s ease-out;
}

.bibliotheque::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #018404, #fb923c, #fbbf24, #018404);
  background-size: 200% 100%;
  animation: gradientMove 3s ease infinite;
}

@keyframes gradientMove {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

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

/* ===== SECTION HEADER ===== */
.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 2rem;
  position: relative;
}

.header-content {
  flex: 1;
}

.title-wrapper {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.75rem;
}

.title-icon {
  font-size: 2.5rem;
  animation: bounce 2s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.section-title {
  font-size: 2.5rem;
  font-weight: 900;
  color: #1a1a1a;
  margin: 0;
}

.highlight {
  background: linear-gradient(135deg, #018404, #fb923c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 900;
}

.title-underline {
  width: 120px;
  height: 4px;
  background: rgba(1, 132, 4, 0.1);
  border-radius: 2px;
  position: relative;
  overflow: hidden;
}

.underline-glow {
  position: absolute;
  top: 0;
  left: 0;
  width: 40%;
  height: 100%;
  background: linear-gradient(90deg, #018404, #fb923c);
  border-radius: 2px;
  animation: glowMove 2s ease-in-out infinite;
}

@keyframes glowMove {
  0%, 100% { left: 0; }
  50% { left: 60%; }
}

.header-badge {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  padding: 0.75rem 1.25rem;
  border-radius: 20px;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
  position: relative;
  overflow: hidden;
}

.header-badge::before {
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

.badge-count {
  font-size: 1.5rem;
  font-weight: 900;
}

.badge-text {
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* ===== INTRO ===== */
.bibliotheque-intro {
  margin-bottom: 2rem;
}

.intro-text {
  font-size: 1.05rem;
  line-height: 1.7;
  color: #475569;
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
}

/* ===== STATS ===== */
.bibliotheque-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  margin-bottom: 2.5rem;
}

.stat-card {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  padding: 1.75rem;
  border-radius: 16px;
  border: 2px solid rgba(1, 132, 4, 0.1);
  position: relative;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation: slideInUp 0.6s ease-out forwards;
  opacity: 0;
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.stat-card:hover {
  transform: translateY(-8px) rotate(-1deg);
  border-color: #018404;
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.2);
}

.stat-icon {
  font-size: 3rem;
  filter: drop-shadow(0 4px 8px rgba(1, 132, 4, 0.2));
}

.stat-content {
  flex: 1;
}

.stat-number {
  font-size: 2.25rem;
  font-weight: 900;
  background: linear-gradient(135deg, #018404, #fb923c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 0.9rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.stat-glow {
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(1, 132, 4, 0.1), transparent 70%);
  opacity: 0;
  transition: opacity 0.5s ease;
  pointer-events: none;
}

.stat-card:hover .stat-glow {
  opacity: 1;
}

/* ===== INFO GRID ===== */
.info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  margin-bottom: 2.5rem;
}

.info-card {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  padding: 2rem;
  border-radius: 20px;
  border: 2px solid rgba(1, 132, 4, 0.1);
  position: relative;
  overflow: hidden;
  transition: all 0.4s ease;
}

.info-card:hover {
  transform: translateY(-4px);
  border-color: #018404;
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.15);
}

.card-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.card-icon {
  font-size: 2rem;
  filter: drop-shadow(0 2px 4px rgba(1, 132, 4, 0.2));
}

.card-title {
  font-size: 1.5rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0;
}

.card-decoration {
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(251, 146, 60, 0.1), transparent 70%);
  pointer-events: none;
}

/* Schedule Card */
.schedule-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.schedule-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  background: white;
  border-radius: 12px;
  border: 2px solid rgba(1, 132, 4, 0.1);
  transition: all 0.3s ease;
}

.schedule-item:hover {
  border-color: #018404;
  transform: translateX(4px);
}

.schedule-item.is-today {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), rgba(251, 146, 60, 0.1));
  border-color: #018404;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.2);
}

.schedule-day {
  font-weight: 700;
  color: #1a1a1a;
  min-width: 140px;
}

.schedule-dots {
  flex: 1;
  height: 2px;
  background: linear-gradient(90deg, #018404, transparent);
  background-size: 10px 2px;
  background-repeat: repeat-x;
}

.schedule-time {
  font-weight: 600;
  color: #018404;
}

/* Catalog Card */
.catalog-description {
  font-size: 1rem;
  line-height: 1.6;
  color: #475569;
  margin-bottom: 1.5rem;
}

.catalog-features {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1.5rem;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.95rem;
  color: #475569;
  font-weight: 600;
}

.feature-item svg {
  color: #018404;
  flex-shrink: 0;
}

.btn-catalog {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  padding: 1rem 1.75rem;
  border-radius: 12px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  border: none;
  text-decoration: none;
  position: relative;
  overflow: hidden;
  box-shadow: 0 8px 20px rgba(1, 132, 4, 0.3);
}

.btn-catalog:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.4);
}

.btn-catalog svg {
  transition: transform 0.3s ease;
}

.btn-catalog:hover svg {
  transform: translateX(4px);
}

.btn-shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  transition: left 0.6s;
}

.btn-catalog:hover .btn-shine {
  left: 100%;
}

/* ===== RECOMMENDED BOOKS ===== */
.recommended-section {
  margin-bottom: 2rem;
}

.recommended-header {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.header-left {
  min-width: 300px;
}

.recommended-title {
  font-size: 1.75rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0 0 0.5rem 0;
}

.recommended-subtitle {
  font-size: 1rem;
  color: #64748b;
  margin: 0;
}

.header-line {
  flex: 1;
  height: 2px;
  background: linear-gradient(90deg, #018404, transparent);
  border-radius: 1px;
}

/* Books Carousel */
.books-carousel {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}

.book-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  border: 2px solid rgba(1, 132, 4, 0.1);
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  animation: slideInUp 0.6s ease-out forwards;
  opacity: 0;
}

.book-card:hover {
  transform: translateY(-12px);
  border-color: #018404;
  box-shadow: 0 16px 40px rgba(1, 132, 4, 0.2);
}

.book-cover-wrapper {
  position: relative;
  overflow: hidden;
}

.book-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: linear-gradient(135deg, #fb923c, #fbbf24);
  color: white;
  padding: 0.4rem 0.75rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  z-index: 2;
  box-shadow: 0 4px 12px rgba(251, 146, 60, 0.4);
}

.book-cover {
  position: relative;
  width: 100%;
  height: 280px;
  overflow: hidden;
}

.book-cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.book-card:hover .book-cover img {
  transform: scale(1.15);
}

.cover-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.book-card:hover .cover-overlay {
  opacity: 1;
}

.btn-view {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 56px;
  height: 56px;
  background: white;
  border: none;
  border-radius: 50%;
  color: #018404;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
}

.btn-view:hover {
  transform: scale(1.1) rotate(10deg);
  background: #018404;
  color: white;
}

.book-info {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.book-title {
  font-size: 1.15rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0;
  line-height: 1.3;
}

.book-author {
  font-size: 0.9rem;
  font-weight: 600;
  color: #018404;
  margin: 0;
}

.book-description {
  font-size: 0.9rem;
  line-height: 1.6;
  color: #64748b;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.book-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 0.5rem;
  padding-top: 1rem;
  border-top: 2px solid rgba(1, 132, 4, 0.1);
}

.book-status {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

.book-status.available {
  color: #16a34a;
}

.book-status.available .status-dot {
  background: #16a34a;
}

.book-status.unavailable {
  color: #dc2626;
}

.book-status.unavailable .status-dot {
  background: #dc2626;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.3); opacity: 0.7; }
}

.btn-reserve {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: rgba(1, 132, 4, 0.1);
  border: 2px solid rgba(1, 132, 4, 0.2);
  border-radius: 12px;
  color: #018404;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-reserve:hover:not(:disabled) {
  background: #018404;
  border-color: #018404;
  color: white;
  transform: translateY(-2px) rotate(5deg);
  box-shadow: 0 6px 16px rgba(1, 132, 4, 0.3);
}

.btn-reserve:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

/* ===== VIEW ALL ===== */
.view-all-section {
  text-align: center;
  margin-top: 2.5rem;
  padding-top: 2rem;
  border-top: 2px solid rgba(1, 132, 4, 0.1);
}

.btn-view-all {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  background: transparent;
  color: #018404;
  border: 2px solid #018404;
  padding: 1rem 2rem;
  border-radius: 16px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  text-decoration: none;
  position: relative;
  overflow: hidden;
}

.btn-view-all::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 0;
  height: 0;
  background: #018404;
  border-radius: 50%;
  transition: width 0.5s, height 0.5s;
  z-index: -1;
}

.btn-view-all:hover::before {
  width: 300%;
  height: 300%;
}

.btn-view-all:hover {
  color: white;
  border-color: #018404;
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.3);
}

.btn-arrow {
  transition: transform 0.3s ease;
}

.btn-view-all:hover .btn-arrow {
  transform: translateX(6px);
  animation: arrowBounce 1s ease-in-out infinite;
}

@keyframes arrowBounce {
  0%, 100% { transform: translateX(6px); }
  50% { transform: translateX(12px); }
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .section-title {
    font-size: 2rem;
  }

  .bibliotheque-stats {
    grid-template-columns: 1fr;
  }

  .books-carousel {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .bibliotheque {
    padding: 1.5rem;
  }

  .section-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 1rem;
  }

  .header-badge {
    align-self: flex-start;
  }

  .section-title {
    font-size: 1.75rem;
  }

  .info-grid {
    grid-template-columns: 1fr;
  }

  .books-carousel {
    grid-template-columns: 1fr;
  }

  .recommended-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .header-line {
    width: 100%;
  }
}

@media (max-width: 480px) {
  .section-title {
    font-size: 1.5rem;
  }

  .title-icon {
    font-size: 2rem;
  }

  .btn-view-all {
    width: 100%;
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