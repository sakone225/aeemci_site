<template>
  <section class="programmes">
    <!-- Section Header moderne -->
    <div class="section-header">
      <div class="header-content">
        <div class="title-wrapper">
          <span class="title-icon">📆</span>
          <h2 class="section-title">
            <span class="highlight">P</span>rogrammes à venir
          </h2>
        </div>
        <div class="title-underline">
          <div class="underline-glow"></div>
        </div>
      </div>
      <div class="header-badge">
        <span class="badge-count">{{ programmes.length }}</span>
        <span class="badge-text">événements</span>
      </div>
    </div>

    <!-- Timeline moderne -->
    <div class="programme-timeline">
      <div
        class="timeline-item"
        v-for="(programme, index) in programmes"
        :key="programme.id"
        :style="{ animationDelay: `${index * 0.15}s` }"
      >
        <!-- Date Badge -->
        <div class="timeline-date-wrapper">
          <div class="timeline-date">
            <div class="date-shine"></div>
            <span class="month">{{ programme.month }}</span>
            <span class="day">{{ programme.day }}</span>
            <span class="year">{{ programme.year }}</span>
          </div>
          <div class="timeline-connector"></div>
        </div>

        <!-- Content Card -->
        <div class="timeline-content">
          <div class="content-glow"></div>
          
          <!-- Image -->
          <div class="timeline-image" v-if="programme.image">
            <div class="image-overlay">
              <svg width="40" height="40" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <path d="M12 8v8M8 12h8"/>
              </svg>
            </div>
            <img :src="programme.image" :alt="programme.title" />
            <div class="image-gradient"></div>
          </div>

          <!-- Text Content -->
          <div class="timeline-text">
            <div class="text-header">
              <h4 class="event-title">{{ programme.title }}</h4>
              <div class="event-badge">
                <div class="badge-dot"></div>
                <span>Bientôt</span>
              </div>
            </div>
            
            <p class="event-description">{{ programme.description }}</p>
            
            <div class="event-actions">
              <a href="#" class="btn btn-primary">
                <span>{{ programme.action }}</span>
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
                <div class="btn-shine"></div>
              </a>
              
              <button class="btn-icon" title="Ajouter au calendrier">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
                  <line x1="16" y1="2" x2="16" y2="6"/>
                  <line x1="8" y1="2" x2="8" y2="6"/>
                  <line x1="3" y1="10" x2="21" y2="10"/>
                  <line x1="12" y1="14" x2="12" y2="18"/>
                  <line x1="10" y1="16" x2="14" y2="16"/>
                </svg>
              </button>
              
              <button class="btn-icon" title="Partager">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <circle cx="18" cy="5" r="3"/>
                  <circle cx="6" cy="12" r="3"/>
                  <circle cx="18" cy="19" r="3"/>
                  <line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/>
                  <line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- View All Button -->
    <div class="view-all-section">
      <a href="/programmes" class="btn btn-view-all">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
          <line x1="16" y1="2" x2="16" y2="6"/>
          <line x1="8" y1="2" x2="8" y2="6"/>
          <line x1="3" y1="10" x2="21" y2="10"/>
        </svg>
        <span>Voir tous les programmes</span>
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
import { ref } from 'vue'

const programmes = ref([
  {
    id: 1,
    month: 'DEC',
    day: '26-28',
    year: '2025',
    title: 'CIMA 2025',
    description: 'Conseil des Imams et Formateurs de l\'AEEMCI',
    action: 'En savoir plus',
    image: 'https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758212841/aeemci_photo_1758212838756_cima.jpeg.jpg'
  },
  {
    id: 2,
    month: 'AG',
    day: '27-28',
    year: '2025',
    title: 'Assemblée Générale 2025',
    description: 'Réunion annuelle des membres de l\'association.',
    action: 'Voir les détails',
    image: 'https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758212759/aeemci_photo_1758212756670_ag.jpeg.jpg'
  }
])
</script>

<style scoped>
/* ===== SECTION PRINCIPALE ===== */
.programmes {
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

.programmes::before {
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

/* ===== TIMELINE ===== */
.programme-timeline {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.timeline-item {
  display: grid;
  grid-template-columns: 140px 1fr;
  gap: 2rem;
  position: relative;
  animation: slideInLeft 0.6s ease-out forwards;
  opacity: 0;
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

/* Date Wrapper */
.timeline-date-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}

.timeline-date {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  padding: 1.25rem 1rem;
  border-radius: 16px;
  box-shadow: 
    0 8px 20px rgba(1, 132, 4, 0.3),
    inset 0 2px 4px rgba(255, 255, 255, 0.2);
  position: relative;
  overflow: hidden;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  cursor: pointer;
  width: 100%;
}

.timeline-item:hover .timeline-date {
  transform: translateY(-4px) rotate(-2deg);
  box-shadow: 
    0 12px 30px rgba(1, 132, 4, 0.4),
    inset 0 2px 4px rgba(255, 255, 255, 0.3);
}

.date-shine {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(45deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transform: rotate(45deg);
  animation: dateShine 3s ease-in-out infinite;
}

@keyframes dateShine {
  0% { transform: translateX(-100%) translateY(-100%) rotate(45deg); }
  100% { transform: translateX(100%) translateY(100%) rotate(45deg); }
}

.month {
  font-size: 0.9rem;
  text-transform: uppercase;
  font-weight: 700;
  letter-spacing: 1px;
  opacity: 0.9;
}

.day {
  font-size: 2rem;
  font-weight: 900;
  margin: 0.25rem 0;
  line-height: 1;
}

.year {
  font-size: 0.85rem;
  font-weight: 600;
  opacity: 0.9;
}

.timeline-connector {
  width: 3px;
  flex: 1;
  background: linear-gradient(to bottom, #018404, rgba(1, 132, 4, 0.2));
  border-radius: 2px;
  margin-top: 1rem;
  position: relative;
}

.timeline-connector::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 10px;
  height: 10px;
  background: #018404;
  border-radius: 50%;
  box-shadow: 0 0 0 4px rgba(1, 132, 4, 0.2);
}

.timeline-item:last-child .timeline-connector {
  display: none;
}

/* ===== CONTENT CARD ===== */
.timeline-content {
  display: flex;
  gap: 1.5rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  padding: 1.5rem;
  border-radius: 20px;
  border: 2px solid rgba(1, 132, 4, 0.1);
  position: relative;
  overflow: hidden;
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.timeline-content::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(1, 132, 4, 0.05), transparent);
  transition: left 0.8s;
}

.timeline-item:hover .timeline-content::before {
  left: 100%;
}

.timeline-item:hover .timeline-content {
  transform: translateX(8px);
  border-color: #018404;
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.15);
}

.content-glow {
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(251, 146, 60, 0.1), transparent 70%);
  pointer-events: none;
  opacity: 0;
  transition: opacity 0.5s ease;
}

.timeline-item:hover .content-glow {
  opacity: 1;
}

/* Image */
.timeline-image {
  position: relative;
  width: 180px;
  height: 180px;
  border-radius: 16px;
  overflow: hidden;
  flex-shrink: 0;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.12);
  transition: transform 0.4s ease;
}

.timeline-item:hover .timeline-image {
  transform: scale(1.05) rotate(-2deg);
}

.timeline-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.timeline-item:hover .timeline-image img {
  transform: scale(1.15);
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(1, 132, 4, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.4s ease;
  z-index: 2;
}

.timeline-image:hover .image-overlay {
  opacity: 1;
}

.image-overlay svg {
  transform: scale(0.8);
  transition: transform 0.3s ease;
}

.timeline-image:hover .image-overlay svg {
  transform: scale(1);
}

.image-gradient {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 50%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.7), transparent);
  z-index: 1;
}

/* Text Content */
.timeline-text {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.text-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
}

.event-title {
  font-size: 1.5rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0;
  line-height: 1.3;
  flex: 1;
}

.event-badge {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  background: linear-gradient(135deg, rgba(251, 146, 60, 0.1), rgba(251, 191, 36, 0.1));
  color: #fb923c;
  padding: 0.4rem 0.75rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border: 1px solid rgba(251, 146, 60, 0.2);
  white-space: nowrap;
}

.badge-dot {
  width: 8px;
  height: 8px;
  background: #fb923c;
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.3); opacity: 0.7; }
}

.event-description {
  font-size: 1rem;
  line-height: 1.6;
  color: #475569;
  margin: 0;
}

/* Actions */
.event-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: auto;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border-radius: 12px;
  font-weight: 700;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  border: none;
  text-decoration: none;
  position: relative;
  overflow: hidden;
}

.btn-primary {
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  box-shadow: 0 6px 16px rgba(1, 132, 4, 0.3);
}

.btn-primary:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 10px 25px rgba(1, 132, 4, 0.4);
}

.btn-primary svg {
  transition: transform 0.3s ease;
}

.btn-primary:hover svg {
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

.btn-icon {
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

.btn-icon:hover {
  background: #018404;
  border-color: #018404;
  color: white;
  transform: translateY(-2px) rotate(5deg);
  box-shadow: 0 6px 16px rgba(1, 132, 4, 0.3);
}

/* ===== VIEW ALL SECTION ===== */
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

  .timeline-item {
    grid-template-columns: 120px 1fr;
    gap: 1.5rem;
  }

  .timeline-image {
    width: 150px;
    height: 150px;
  }
}

@media (max-width: 768px) {
  .programmes {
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

  .timeline-item {
    grid-template-columns: 1fr;
    gap: 1.25rem;
  }

  .timeline-date-wrapper {
    flex-direction: row;
    align-items: center;
    gap: 1rem;
  }

  .timeline-date {
    width: auto;
    min-width: 100px;
  }

  .timeline-connector {
    width: 100%;
    height: 3px;
    margin-top: 0;
  }

  .timeline-connector::before {
    left: 0;
    top: 50%;
    transform: translate(0, -50%);
  }

  .timeline-content {
    flex-direction: column;
    padding: 1.25rem;
  }

  .timeline-image {
    width: 100%;
    height: 200px;
  }

  .event-actions {
    flex-wrap: wrap;
  }

  .btn-primary {
    flex: 1;
    min-width: 100%;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  .section-title {
    font-size: 1.5rem;
  }

  .title-icon {
    font-size: 2rem;
  }

  .event-title {
    font-size: 1.25rem;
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