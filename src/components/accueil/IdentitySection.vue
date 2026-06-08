<template>
  <section class="identity">
    <!-- Section Header moderne -->
    <div class="section-header">
      <div class="header-content">
        <div class="title-wrapper">
          <span class="title-icon">👤</span>
          <h2 class="section-title">
            <span class="highlight">J</span>e suis AEEMCIste
          </h2>
        </div>
        <div class="title-underline">
          <div class="underline-glow"></div>
        </div>
      </div>
      <div class="header-badge">
        <div class="badge-icon">🌟</div>
        <span class="badge-text">Rejoignez-nous</span>
      </div>
    </div>

    <!-- Content principal -->
    <div class="identity-container">
      <!-- Texte et Stats -->
      <div class="identity-text-section">
        <!-- Description -->
        <div class="description-card">
          <div class="quote-icon">💚</div>
          <p class="description-text">
            Rejoignez la communauté des <strong>AEEMCIstes</strong> et participez 
            à la construction d'un avenir meilleur pour la jeunesse musulmane de Côte d'Ivoire.
          </p>
          <div class="description-decoration"></div>
        </div>

        <!-- Stats avec animation -->
        <div class="identity-stats">
          <div 
            class="stat-card"
            v-for="(stat, index) in stats"
            :key="stat.id"
            :style="{ animationDelay: `${index * 0.15}s` }"
          >
            <div class="stat-icon-wrapper">
              <div class="stat-icon-glow"></div>
              <div class="stat-icon">{{ stat.icon }}</div>
            </div>
            <div class="stat-content">
              <div class="stat-number" :data-count="stat.count">0</div>
              <div class="stat-label">{{ stat.label }}</div>
            </div>
            <div class="stat-progress">
              <div class="progress-bar" :style="{ width: stat.progress + '%' }"></div>
            </div>
          </div>
        </div>

        <!-- Avantages -->
        <div class="benefits-section">
          <h3 class="benefits-title">Pourquoi nous rejoindre ?</h3>
          <div class="benefits-list">
            <div 
              class="benefit-item"
              v-for="(benefit, index) in benefits"
              :key="benefit.id"
              :style="{ animationDelay: `${index * 0.1}s` }"
            >
              <div class="benefit-icon">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                  <polyline points="20 6 9 17 4 12"/>
                </svg>
              </div>
              <span class="benefit-text">{{ benefit.text }}</span>
            </div>
          </div>
        </div>

        <!-- Boutons d'action -->
        <div class="action-buttons">
          <a href="/adhesion" class="btn btn-primary">
            <span>Devenir membre</span>
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
            <div class="btn-shine"></div>
          </a>
          
          <a href="/a-propos" class="btn btn-secondary">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <circle cx="12" cy="12" r="10"/>
              <line x1="12" y1="16" x2="12" y2="12"/>
              <line x1="12" y1="8" x2="12.01" y2="8"/>
            </svg>
            <span>En savoir plus</span>
          </a>
        </div>
      </div>

      <!-- Image Section -->
      <div class="identity-image-section">
        <div class="image-wrapper">
          <div class="image-decoration-1"></div>
          <div class="image-decoration-2"></div>
          <div class="image-decoration-3"></div>
          
          <div class="image-container">
            <img 
              src="../../assets/aeemciste.jpeg" 
              alt="Membres AEEMCI" 
              class="main-image"
            />
            <div class="image-overlay">
              <div class="overlay-content">
                <div class="overlay-icon">👥</div>
                <p class="overlay-text">Une communauté unie</p>
              </div>
            </div>
          </div>

          <!-- Floating badges -->
          <div class="floating-badge badge-1">
            <div class="badge-content">
              <div class="badge-emoji">🎓</div>
              <span>Formation</span>
            </div>
          </div>
          
          <div class="floating-badge badge-2">
            <div class="badge-content">
              <div class="badge-emoji">🤝</div>
              <span>Solidarité</span>
            </div>
          </div>
          
          <div class="floating-badge badge-3">
            <div class="badge-content">
              <div class="badge-emoji">📚</div>
              <span>Savoir</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Section témoignages (optionnel) -->
    <div class="testimonial-section">
      <div class="testimonial-card">
        <div class="testimonial-quote">"</div>
        <p class="testimonial-text">
          L'AEEMCI m'a permis de développer mes compétences en leadership et de 
          contribuer positivement à ma communauté.
        </p>
        <div class="testimonial-author">
          <div class="author-avatar">👨‍🎓</div>
          <div class="author-info">
            <div class="author-name">Membre actif</div>
            <div class="author-role">Étudiant en ingénierie</div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// Stats
const stats = ref([
  {
    id: 1,
    icon: '📅',
    count: 50,
    label: 'Années d\'existence',
    progress: 100
  },
  {
    id: 2,
    icon: '👥',
    count: 30000,
    label: 'Membres actifs',
    progress: 85
  },
  {
    id: 3,
    icon: '📍',
    count: 1000,
    label: 'Sections locales',
    progress: 75
  }
])

// Avantages
const benefits = ref([
  { id: 1, text: 'Formation continue en leadership islamique' },
  { id: 2, text: 'Réseau de jeunes musulmans engagés' },
  { id: 3, text: 'Activités culturelles et spirituelles' },
  { id: 4, text: 'Opportunités de bénévolat' },
  { id: 5, text: 'Développement personnel et professionnel' }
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
        counter.textContent = Math.ceil(current).toLocaleString()
        requestAnimationFrame(updateCounter)
      } else {
        if (target >= 1000) {
          counter.textContent = (target / 1000).toFixed(0) + 'k+'
        } else {
          counter.textContent = target + '+'
        }
      }
    }
    
    updateCounter()
  })
}

onMounted(() => {
  // Observer pour l'animation des compteurs
  if ('IntersectionObserver' in window) {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting && entry.target.classList.contains('identity-stats')) {
          animateCounters()
          observer.unobserve(entry.target)
        }
      })
    }, { threshold: 0.1 })
    
    const statsElement = document.querySelector('.identity-stats')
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
.identity {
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

.identity::before {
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
  margin-bottom: 2.5rem;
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
  gap: 0.75rem;
  background: linear-gradient(135deg, #fbbf24, #fb923c);
  color: white;
  padding: 0.75rem 1.5rem;
  border-radius: 20px;
  box-shadow: 0 4px 12px rgba(251, 146, 60, 0.4);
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
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
  animation: badgeShine 3s ease-in-out infinite;
}

@keyframes badgeShine {
  0% { left: -100%; }
  50% { left: 100%; }
  100% { left: 100%; }
}

.badge-icon {
  font-size: 1.5rem;
  animation: rotate 3s ease-in-out infinite;
}

@keyframes rotate {
  0%, 100% { transform: rotate(0deg); }
  50% { transform: rotate(15deg); }
}

.badge-text {
  font-size: 0.9rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* ===== CONTAINER ===== */
.identity-container {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 3rem;
  align-items: start;
}

/* ===== TEXT SECTION ===== */
.identity-text-section {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

/* Description Card */
.description-card {
  position: relative;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  padding: 2rem;
  border-radius: 16px;
  border-left: 4px solid #018404;
  overflow: hidden;
}

.quote-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  filter: drop-shadow(0 2px 4px rgba(1, 132, 4, 0.2));
}

.description-text {
  font-size: 1.1rem;
  line-height: 1.8;
  color: #475569;
  margin: 0;
}

.description-text strong {
  color: #018404;
  font-weight: 800;
}

.description-decoration {
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(251, 146, 60, 0.1), transparent 70%);
  pointer-events: none;
}

/* Stats Cards */
.identity-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.25rem;
}

.stat-card {
  background: white;
  border: 2px solid rgba(1, 132, 4, 0.1);
  border-radius: 16px;
  padding: 1.5rem;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
  overflow: hidden;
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
  transform: translateY(-8px);
  border-color: #018404;
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.2);
}

.stat-icon-wrapper {
  position: relative;
  width: 50px;
  height: 50px;
  margin: 0 auto 1rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.stat-icon-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(1, 132, 4, 0.2), transparent 70%);
  border-radius: 50%;
  animation: iconPulse 2s ease-in-out infinite;
}

@keyframes iconPulse {
  0%, 100% { transform: scale(1); opacity: 0.5; }
  50% { transform: scale(1.2); opacity: 0.8; }
}

.stat-icon {
  font-size: 2rem;
  filter: drop-shadow(0 2px 4px rgba(1, 132, 4, 0.2));
  position: relative;
  z-index: 1;
}

.stat-content {
  text-align: center;
  margin-bottom: 1rem;
}

.stat-number {
  font-size: 2rem;
  font-weight: 900;
  background: linear-gradient(135deg, #018404, #fb923c);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 0.85rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.stat-progress {
  width: 100%;
  height: 4px;
  background: rgba(1, 132, 4, 0.1);
  border-radius: 2px;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #018404, #fb923c);
  border-radius: 2px;
  transition: width 1s ease-out;
}

/* Benefits Section */
.benefits-section {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  padding: 1.75rem;
  border-radius: 16px;
  border: 2px solid rgba(1, 132, 4, 0.1);
}

.benefits-title {
  font-size: 1.25rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0 0 1.25rem 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.benefits-title::before {
  content: '✨';
  font-size: 1.5rem;
}

.benefits-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.benefit-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  background: white;
  border-radius: 12px;
  transition: all 0.3s ease;
  animation: slideInLeft 0.6s ease-out forwards;
  opacity: 0;
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.benefit-item:hover {
  transform: translateX(8px);
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.1);
}

.benefit-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: linear-gradient(135deg, #018404, #016a03);
  border-radius: 8px;
  color: white;
  flex-shrink: 0;
}

.benefit-text {
  font-size: 0.95rem;
  font-weight: 600;
  color: #475569;
}

/* Action Buttons */
.action-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem 2rem;
  border-radius: 12px;
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  border: none;
  text-decoration: none;
  position: relative;
  overflow: hidden;
  flex: 1;
  justify-content: center;
}

.btn-primary {
  background: linear-gradient(135deg, #fbbf24, #fb923c);
  color: white;
  box-shadow: 0 8px 20px rgba(251, 146, 60, 0.4);
}

.btn-primary:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 12px 30px rgba(251, 146, 60, 0.5);
}

.btn-secondary {
  background: transparent;
  color: #018404;
  border: 2px solid #018404;
}

.btn-secondary:hover {
  background: #018404;
  color: white;
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(1, 132, 4, 0.3);
}

.btn svg {
  transition: transform 0.3s ease;
}

.btn:hover svg {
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

.btn-primary:hover .btn-shine {
  left: 100%;
}

/* ===== IMAGE SECTION ===== */
.identity-image-section {
  position: relative;
}

.image-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  min-height: 500px;
}

.image-container {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
  z-index: 2;
}

.main-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.image-container:hover .main-image {
  transform: scale(1.08);
}

.image-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 40%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
  display: flex;
  align-items: flex-end;
  padding: 2rem;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.image-container:hover .image-overlay {
  opacity: 1;
}

.overlay-content {
  color: white;
  text-align: center;
  width: 100%;
}

.overlay-icon {
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.overlay-text {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0;
}

/* Decorations */
.image-decoration-1,
.image-decoration-2,
.image-decoration-3 {
  position: absolute;
  border-radius: 20px;
  z-index: 1;
}

.image-decoration-1 {
  top: -20px;
  left: -20px;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), transparent);
  border: 2px solid rgba(1, 132, 4, 0.2);
}

.image-decoration-2 {
  bottom: -20px;
  right: -20px;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, transparent, rgba(251, 146, 60, 0.1));
  border: 2px solid rgba(251, 146, 60, 0.2);
}

.image-decoration-3 {
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 110%;
  height: 110%;
  background: transparent;
  border: 3px solid rgba(251, 191, 36, 0.3);
  animation: pulse-border 3s ease-in-out infinite;
}

@keyframes pulse-border {
  0%, 100% { transform: translate(-50%, -50%) scale(1); opacity: 0.5; }
  50% { transform: translate(-50%, -50%) scale(1.05); opacity: 0.8; }
}

/* Floating Badges */
.floating-badge {
  position: absolute;
  background: white;
  padding: 0.75rem 1.25rem;
  border-radius: 16px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
  z-index: 3;
  animation: float 3s ease-in-out infinite;
}

.badge-1 {
  top: 10%;
  right: -10%;
  animation-delay: 0s;
}

.badge-2 {
  top: 50%;
  left: -15%;
  animation-delay: 1s;
}

.badge-3 {
  bottom: 15%;
  right: -10%;
  animation-delay: 2s;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
}

.badge-content {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.badge-emoji {
  font-size: 1.5rem;
}

.badge-content span {
  font-size: 0.9rem;
  font-weight: 700;
  color: #018404;
}

/* ===== TESTIMONIAL ===== */
.testimonial-section {
  margin-top: 3rem;
  padding-top: 2.5rem;
  border-top: 2px solid rgba(1, 132, 4, 0.1);
}

.testimonial-card {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  padding: 2.5rem;
  border-radius: 20px;
  border: 2px solid rgba(1, 132, 4, 0.1);
  position: relative;
  overflow: hidden;
}

.testimonial-quote {
  font-size: 5rem;
  font-weight: 900;
  color: rgba(1, 132, 4, 0.1);
  line-height: 1;
  margin-bottom: 1rem;
}

.testimonial-text {
  font-size: 1.15rem;
  line-height: 1.8;
  color: #475569;
  font-style: italic;
  margin: 0 0 2rem 0;
  max-width: 600px;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.author-avatar {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #018404, #016a03);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
}

.author-info {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.author-name {
  font-size: 1.05rem;
  font-weight: 800;
  color: #1a1a1a;
}

.author-role {
  font-size: 0.9rem;
  font-weight: 600;
  color: #64748b;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .identity-container {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .identity-stats {
    grid-template-columns: 1fr;
  }

  .floating-badge {
    display: none;
  }
}

@media (max-width: 768px) {
  .identity {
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

  .action-buttons {
    flex-direction: column;
  }

  .image-wrapper {
    min-height: 300px;
  }
}

@media (max-width: 480px) {
  .section-title {
    font-size: 1.5rem;
  }

  .title-icon {
    font-size: 2rem;
  }

  .benefits-list {
    gap: 0.5rem;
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