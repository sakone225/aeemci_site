<template>
  <section class="formations">
    <!-- Section Header moderne -->
    <div class="section-header">
      <div class="header-content">
        <div class="title-wrapper">
          <span class="title-icon">🎓</span>
          <h2 class="section-title">
            <span class="highlight">F</span>ormations
          </h2>
        </div>
        <div class="title-underline">
          <div class="underline-glow"></div>
        </div>
      </div>
      <div class="header-badge">
        <span class="badge-count">{{ formations.length }}</span>
        <span class="badge-text">programmes</span>
      </div>
    </div>

    <!-- Intro description -->
    <div class="formations-intro">
      <p class="intro-text">
        Développez vos compétences avec nos formations complètes alliant 
        enseignement islamique et savoir-faire moderne.
      </p>
    </div>

    <!-- Filtres de niveau -->
    <div class="filters-section">
      <div class="filters-wrapper">
        <button 
          v-for="level in levels"
          :key="level"
          @click="selectedLevel = level"
          :class="['filter-btn', { active: selectedLevel === level }]"
        >
          <span>{{ level }}</span>
          <div class="filter-shine"></div>
        </button>
      </div>
    </div>

    <!-- Grille de formations -->
    <div class="formations-grid">
      <div 
        class="formation-card"
        v-for="(formation, index) in filteredFormations"
        :key="formation.id"
        :style="{ animationDelay: `${index * 0.1}s` }"
      >
        <!-- Badge niveau -->
        <div class="level-badge" :class="getLevelClass(formation.level)">
          <div class="badge-dot"></div>
          <span>{{ formation.level }}</span>
        </div>

        <!-- Icône de formation -->
        <div class="formation-icon-wrapper">
          <div class="icon-glow"></div>
          <div class="formation-icon">{{ formation.icon }}</div>
        </div>

        <!-- Contenu -->
        <div class="formation-content">
          <h4 class="formation-title">{{ formation.title }}</h4>
          <p class="formation-description">{{ formation.description }}</p>

          <!-- Détails -->
          <div class="formation-meta">
            <div class="meta-item">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <polyline points="12 6 12 12 16 14"/>
              </svg>
              <span>{{ formation.duration }}</span>
            </div>
            <div class="meta-divider"></div>
            <div class="meta-item">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
                <circle cx="9" cy="7" r="4"/>
                <path d="M23 21v-2a4 4 0 0 0-3-3.87"/>
                <path d="M16 3.13a4 4 0 0 1 0 7.75"/>
              </svg>
              <span>{{ formation.participants || 'Illimité' }}</span>
            </div>
          </div>

          <!-- Actions -->
          <div class="formation-actions">
            <a :href="`/formations/${formation.id}`" class="btn btn-primary">
              <span>En savoir plus</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
              <div class="btn-shine"></div>
            </a>
            
            <button class="btn-icon" @click="toggleFavorite(formation.id)" :title="formation.isFavorite ? 'Retirer des favoris' : 'Ajouter aux favoris'">
              <svg v-if="!formation.isFavorite" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/>
              </svg>
              <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="currentColor" stroke="currentColor" stroke-width="2">
                <path d="M19 21l-7-5-7 5V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2z"/>
              </svg>
            </button>
          </div>
        </div>

        <!-- Decorative elements -->
        <div class="card-decoration"></div>
      </div>
    </div>

    <!-- Message si aucune formation -->
    <div v-if="filteredFormations.length === 0" class="no-formations">
      <div class="no-formations-icon">🎓</div>
      <p class="no-formations-text">Aucune formation disponible pour ce niveau.</p>
      <button @click="selectedLevel = 'Tous'" class="btn btn-reset">
        Voir toutes les formations
      </button>
    </div>

    <!-- View All Button -->
    <div class="view-all-section" v-if="filteredFormations.length > 0">
      <a href="/formations" class="btn btn-view-all">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M22 10v6M2 10l10-5 10 5-10 5z"/>
          <path d="M6 12v5c3 3 9 3 12 0v-5"/>
        </svg>
        <span>Explorer toutes les formations</span>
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
import { ref, computed } from 'vue'

// Niveaux disponibles
const levels = ref(['Tous', 'Tous niveaux', 'Débutant', 'Intermédiaire', 'Avancé'])
const selectedLevel = ref('Tous')

// Formations
const formations = ref([
  {
    id: 1,
    icon: '📚',
    title: 'Leadership islamique',
    description: 'Développez vos compétences en leadership selon les principes islamiques',
    duration: '3 mois',
    level: 'Tous niveaux',
    participants: '25 max',
    isFavorite: false
  },
  {
    id: 2,
    icon: '🗣️',
    title: 'Arabe & Coran',
    description: 'Apprenez la langue arabe et mémorisez le Coran avec nos professeurs',
    duration: '6 mois',
    level: 'Débutant',
    participants: '20 max',
    isFavorite: false
  },
  {
    id: 3,
    icon: '📖',
    title: 'Sciences islamiques',
    description: 'Approfondissez vos connaissances en sciences islamiques',
    duration: '1 an',
    level: 'Intermédiaire',
    participants: '30 max',
    isFavorite: false
  },
  {
    id: 4,
    icon: '💻',
    title: 'Informatique & Numérique',
    description: 'Maîtrisez les outils informatiques et numériques modernes',
    duration: '2 mois',
    level: 'Tous niveaux',
    participants: '15 max',
    isFavorite: false
  },
  {
    id: 5,
    icon: '🎤',
    title: 'Art Oratoire',
    description: 'Développez votre éloquence et votre capacité à parler en public',
    duration: '2 mois',
    level: 'Tous niveaux',
    participants: '20 max',
    isFavorite: false
  },
  {
    id: 6,
    icon: '🧑‍💼',
    title: 'Management & Leadership',
    description: 'Perfectionnez vos compétences en gestion et leadership',
    duration: '3 mois',
    level: 'Intermédiaire',
    participants: '25 max',
    isFavorite: false
  },
  {
    id: 7,
    icon: '🫱🏽‍🫲🏾',
    title: 'Civisme & Citoyenneté',
    description: 'Renforcez vos valeurs civiques et votre engagement citoyen',
    duration: '2 mois',
    level: 'Tous niveaux',
    participants: '30 max',
    isFavorite: false
  },
  {
    id: 8,
    icon: '🇬🇧',
    title: 'Cours d\'Anglais',
    description: 'Perfectionnez votre anglais écrit et oral avec des natifs',
    duration: '4 mois',
    level: 'Débutant',
    participants: '15 max',
    isFavorite: false
  }
])

// Formations filtrées
const filteredFormations = computed(() => {
  if (selectedLevel.value === 'Tous') {
    return formations.value
  }
  return formations.value.filter(f => f.level === selectedLevel.value)
})

// Fonction pour obtenir la classe du niveau
const getLevelClass = (level) => {
  const classes = {
    'Tous niveaux': 'level-all',
    'Débutant': 'level-beginner',
    'Intermédiaire': 'level-intermediate',
    'Avancé': 'level-advanced'
  }
  return classes[level] || 'level-all'
}

// Toggle favoris
const toggleFavorite = (formationId) => {
  const formation = formations.value.find(f => f.id === formationId)
  if (formation) {
    formation.isFavorite = !formation.isFavorite
  }
}
</script>

<style scoped>
/* ===== SECTION PRINCIPALE ===== */
.formations {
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

.formations::before {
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
.formations-intro {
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

/* ===== FILTRES ===== */
.filters-section {
  margin-bottom: 2.5rem;
}

.filters-wrapper {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.filter-btn {
  position: relative;
  padding: 0.75rem 1.5rem;
  background: rgba(1, 132, 4, 0.05);
  border: 2px solid rgba(1, 132, 4, 0.1);
  border-radius: 16px;
  color: #475569;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
  overflow: hidden;
}

.filter-btn:hover {
  background: rgba(1, 132, 4, 0.1);
  border-color: #018404;
  transform: translateY(-2px);
}

.filter-btn.active {
  background: linear-gradient(135deg, #018404, #016a03);
  border-color: #018404;
  color: white;
  box-shadow: 0 6px 16px rgba(1, 132, 4, 0.3);
}

.filter-shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: left 0.6s;
}

.filter-btn:hover .filter-shine {
  left: 100%;
}

/* ===== GRILLE FORMATIONS ===== */
.formations-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.75rem;
  margin-bottom: 2rem;
}

.formation-card {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  border-radius: 20px;
  padding: 1.75rem;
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

.formation-card:hover {
  transform: translateY(-12px) rotate(-1deg);
  border-color: #018404;
  box-shadow: 0 16px 40px rgba(1, 132, 4, 0.2);
}

.card-decoration {
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(251, 146, 60, 0.1), transparent 70%);
  opacity: 0;
  transition: opacity 0.5s ease;
  pointer-events: none;
}

.formation-card:hover .card-decoration {
  opacity: 1;
}

/* Badge niveau */
.level-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.4rem 0.75rem;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  border: 1px solid;
  z-index: 2;
}

.badge-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.3); opacity: 0.7; }
}

.level-all {
  background: linear-gradient(135deg, rgba(34, 197, 94, 0.1), rgba(22, 163, 74, 0.1));
  color: #16a34a;
  border-color: rgba(22, 163, 74, 0.3);
}

.level-all .badge-dot {
  background: #16a34a;
}

.level-beginner {
  background: linear-gradient(135deg, rgba(59, 130, 246, 0.1), rgba(37, 99, 235, 0.1));
  color: #2563eb;
  border-color: rgba(37, 99, 235, 0.3);
}

.level-beginner .badge-dot {
  background: #2563eb;
}

.level-intermediate {
  background: linear-gradient(135deg, rgba(251, 146, 60, 0.1), rgba(249, 115, 22, 0.1));
  color: #f97316;
  border-color: rgba(249, 115, 22, 0.3);
}

.level-intermediate .badge-dot {
  background: #f97316;
}

.level-advanced {
  background: linear-gradient(135deg, rgba(220, 38, 38, 0.1), rgba(185, 28, 28, 0.1));
  color: #dc2626;
  border-color: rgba(185, 28, 28, 0.3);
}

.level-advanced .badge-dot {
  background: #dc2626;
}

/* Icône */
.formation-icon-wrapper {
  position: relative;
  width: 80px;
  height: 80px;
  margin: 0 auto 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-glow {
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

.formation-icon {
  font-size: 3rem;
  filter: drop-shadow(0 4px 8px rgba(1, 132, 4, 0.2));
  position: relative;
  z-index: 1;
}

/* Contenu */
.formation-content {
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.formation-title {
  font-size: 1.15rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0;
  line-height: 1.3;
}

.formation-description {
  font-size: 0.9rem;
  line-height: 1.6;
  color: #64748b;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Meta info */
.formation-meta {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  padding: 1rem;
  background: rgba(1, 132, 4, 0.05);
  border-radius: 12px;
  border: 1px solid rgba(1, 132, 4, 0.1);
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
  font-weight: 600;
  color: #475569;
}

.meta-item svg {
  color: #018404;
  flex-shrink: 0;
}

.meta-divider {
  width: 2px;
  height: 20px;
  background: rgba(1, 132, 4, 0.2);
  border-radius: 1px;
}

/* Actions */
.formation-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-top: 0.5rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem;
  border-radius: 12px;
  font-weight: 700;
  font-size: 0.9rem;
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
  width: 44px;
  height: 44px;
  background: rgba(1, 132, 4, 0.1);
  border: 2px solid rgba(1, 132, 4, 0.2);
  border-radius: 12px;
  color: #018404;
  cursor: pointer;
  transition: all 0.3s ease;
  flex-shrink: 0;
}

.btn-icon:hover {
  background: #018404;
  border-color: #018404;
  color: white;
  transform: translateY(-2px) rotate(5deg);
  box-shadow: 0 6px 16px rgba(1, 132, 4, 0.3);
}

/* ===== NO FORMATIONS ===== */
.no-formations {
  text-align: center;
  padding: 4rem 2rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  border-radius: 16px;
  border: 2px dashed rgba(1, 132, 4, 0.2);
  margin-bottom: 2rem;
}

.no-formations-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  opacity: 0.5;
}

.no-formations-text {
  font-size: 1.25rem;
  font-weight: 700;
  color: #64748b;
  margin-bottom: 1.5rem;
}

.btn-reset {
  background: #018404;
  color: white;
}

.btn-reset:hover {
  background: #016a03;
  transform: translateY(-2px);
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
@media (max-width: 1200px) {
  .formations-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 992px) {
  .formations-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .section-title {
    font-size: 2rem;
  }
}

@media (max-width: 768px) {
  .formations {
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

  .formations-grid {
    grid-template-columns: 1fr;
  }

  .filters-wrapper {
    justify-content: flex-start;
  }

  .filter-btn {
    font-size: 0.85rem;
    padding: 0.6rem 1.25rem;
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