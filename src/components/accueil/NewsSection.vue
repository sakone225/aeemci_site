<template>
  <section class="actualites">
    <!-- Section Header avec animation -->
    <div class="section-header">
      <div class="header-content">
        <div class="title-wrapper">
          <span class="title-icon">📰</span>
          <h2 class="section-title">
            <span class="highlight">A</span>ctualités
          </h2>
          <!-- SUPPRIME: {{ actualites }} - Ceci affichait les donnees brutes -->
        </div>
        <div class="title-underline">
          <div class="underline-glow"></div>
        </div>
      </div>
      <div class="header-decoration">
        <div class="decoration-dot"></div>
        <div class="decoration-dot"></div>
        <div class="decoration-dot"></div>
      </div>
    </div>
    
    <!-- Loading state amélioré -->
    <div v-if="loading" class="loading-state">
      <div class="loading-container">
        <div class="loading-spinner">
          <div class="spinner-ring"></div>
          <div class="spinner-ring"></div>
          <div class="spinner-ring"></div>
        </div>
        <p class="loading-text">Chargement des actualités...</p>
        <div class="loading-dots">
          <span></span>
          <span></span>
          <span></span>
        </div>
      </div>
    </div>
    
    <!-- Error state amélioré -->
    <div v-else-if="error && actualites.length === 0" class="error-state">
      <div class="error-icon">❌</div>
      <p class="error-message">Erreur lors du chargement des actualités</p>
      <p class="error-details">{{ error }}</p>
      <button @click="loadActualites" class="btn btn-retry">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M21.5 2v6h-6M2.5 22v-6h6M2 11.5a10 10 0 0 1 18.8-4.3M22 12.5a10 10 0 0 1-18.8 4.2"/>
        </svg>
        <span>Réessayer</span>
      </button>
    </div>
    
    <!-- Featured article (article principal) -->
    <div v-else-if="featuredArticle" class="news-container">
      <div class="news-item featured" @click="openDetail(featuredArticle)">
        <div class="featured-badge">
          <div class="badge-ping"></div>
          <div class="badge-dot"></div>
          <span>À la une</span>
        </div>
        
        <div class="news-content">
          <div class="content-header">
            <h3 class="news-title">{{ featuredArticle.title }}</h3>
            <div class="news-meta">
              <span class="meta-item">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
                  <line x1="16" y1="2" x2="16" y2="6"/>
                  <line x1="8" y1="2" x2="8" y2="6"/>
                  <line x1="3" y1="10" x2="21" y2="10"/>
                </svg>
                <span>{{ featuredArticle.date }}</span>
              </span>
              <span v-if="featuredArticle.lieu" class="meta-item">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                  <circle cx="12" cy="10" r="3"/>
                </svg>
                <span>{{ featuredArticle.lieu }}</span>
              </span>
              <span v-if="featuredArticle.type" class="meta-item type-badge" :class="'type-' + featuredArticle.type">
                {{ getTypeLabel(featuredArticle.type) }}
              </span>
            </div>
          </div>
          
          <p class="news-excerpt">{{ featuredArticle.excerpt }}</p>
          
          <div class="event-details" v-if="featuredArticle.content">
            <div class="details-header">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                <polyline points="14 2 14 8 20 8"/>
                <line x1="16" y1="13" x2="8" y2="13"/>
                <line x1="16" y1="17" x2="8" y2="17"/>
                <polyline points="10 9 9 9 8 9"/>
              </svg>
              <strong>Contenu détaillé</strong>
            </div>
            <div class="details-content" v-html="truncateText(featuredArticle.content, 200)"></div>
          </div>
          
          <button class="btn btn-primary" @click.stop="openDetail(featuredArticle)">
            <span>Lire l'article complet</span>
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M5 12h14M12 5l7 7-7 7"/>
            </svg>
            <div class="btn-shine"></div>
          </button>
        </div>
        
        <div class="news-image" v-if="featuredArticle.image">
          <div class="image-overlay"></div>
          <img :src="featuredArticle.image" :alt="featuredArticle.title" class="img-responsive" />
          <div class="image-gradient"></div>
        </div>
      </div>
      
      <!-- Other articles carousel -->
      <div v-if="otherArticles.length > 0" class="other-news-section">
        <div class="other-news-header">
          <h3 class="other-news-title">Autres actualités</h3>
          <div class="header-line"></div>
        </div>
        <div class="other-news-grid">
          <div 
            v-for="article in otherArticles" 
            :key="article.id" 
            class="other-news-card"
            @click="openDetail(article)"
          >
            <div class="card-image" v-if="article.image">
              <img :src="article.image" :alt="article.title" />
              <div class="card-overlay"></div>
            </div>
            <div class="card-content">
              <span class="card-type" :class="'type-' + article.type">{{ getTypeLabel(article.type) }}</span>
              <h4 class="card-title">{{ article.title }}</h4>
              <p class="card-excerpt">{{ truncateText(article.excerpt, 80) }}</p>
              <div class="card-meta">
                <span class="card-date">{{ article.date }}</span>
                <span v-if="article.lieu" class="card-lieu">{{ article.lieu }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- No articles state -->
    <div v-else-if="!loading && actualites.length === 0" class="no-articles">
      <div class="no-articles-icon">📰</div>
      <p class="no-articles-text">Aucune actualité disponible pour le moment.</p>
      <p class="no-articles-subtext">Revenez bientôt pour découvrir nos dernières nouvelles !</p>
    </div>
    
    <!-- View all button -->
    <div class="view-all-section">
      <a href="/actualites" class="btn btn-view-all">
        <span>Voir toutes les actualités</span>
        <div class="btn-arrow">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
        </div>
      </a>
    </div>

    <!-- Modal de détail -->
    <Teleport to="body">
      <div v-if="showDetailModal" class="modal-overlay" @click.self="closeDetail">
        <div class="modal-container">
          <button class="modal-close" @click="closeDetail">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18"/>
              <line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
          
          <div class="modal-content" v-if="selectedArticle">
            <!-- Image principale -->
            <div class="modal-image" v-if="selectedArticle.image">
              <img :src="selectedArticle.image" :alt="selectedArticle.title" />
              <div class="modal-image-overlay"></div>
            </div>
            
            <!-- Contenu -->
            <div class="modal-body">
              <div class="modal-header">
                <span class="modal-type" :class="'type-' + selectedArticle.type">
                  {{ getTypeLabel(selectedArticle.type) }}
                </span>
                <h2 class="modal-title">{{ selectedArticle.title }}</h2>
                <div class="modal-meta">
                  <span class="meta-item">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
                      <line x1="16" y1="2" x2="16" y2="6"/>
                      <line x1="8" y1="2" x2="8" y2="6"/>
                      <line x1="3" y1="10" x2="21" y2="10"/>
                    </svg>
                    {{ selectedArticle.date }}
                  </span>
                  <span v-if="selectedArticle.lieu" class="meta-item">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                      <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                      <circle cx="12" cy="10" r="3"/>
                    </svg>
                    {{ selectedArticle.lieu }}
                  </span>
                </div>
              </div>
              
              <div class="modal-excerpt" v-if="selectedArticle.excerpt">
                <p>{{ selectedArticle.excerpt }}</p>
              </div>
              
              <div class="modal-description" v-if="selectedArticle.content">
                <h3>Détails</h3>
                <div class="description-content" v-html="selectedArticle.content"></div>
              </div>
              
              <!-- Galerie photos -->
              <div class="modal-gallery" v-if="selectedArticle.photos && selectedArticle.photos.length > 0">
                <h3>Photos</h3>
                <div class="gallery-grid">
                  <div 
                    v-for="(photo, index) in selectedArticle.photos" 
                    :key="index" 
                    class="gallery-item"
                    @click="openPhoto(photo)"
                  >
                    <img :src="photo" :alt="'Photo ' + (index + 1)" />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </Teleport>

    <!-- Modal photo plein écran -->
    <Teleport to="body">
      <div v-if="showPhotoModal" class="photo-modal-overlay" @click="closePhoto">
        <img :src="selectedPhoto" class="photo-modal-image" @click.stop />
        <button class="photo-modal-close" @click="closePhoto">
          <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="6" x2="6" y2="18"/>
            <line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>
    </Teleport>
  </section>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'

// URL de l'API
const API_URL = 'https://api.aeemci-ce.ci/api_mobile/aeemci_actualites_api.php'

// État réactif
const actualites = ref([])
const loading = ref(false)
const error = ref(null)
const showDetailModal = ref(false)
const selectedArticle = ref(null)
const showPhotoModal = ref(false)
const selectedPhoto = ref(null)

// Labels des types
const typeLabels = {
  'evenement': 'Événement',
  'annonce': 'Annonce',
  'activite': 'Activité',
  'communique': 'Communiqué'
}

const getTypeLabel = (type) => {
  return typeLabels[type] || type || 'Actualité'
}

// Formater une actualité depuis l'API
const formatActualite = (item) => {
  // Déterminer la date à afficher
  let dateDisplay = ''
  if (item.date_specifique) {
    dateDisplay = formatDate(item.date_specifique)
  } else if (item.date_debut) {
    dateDisplay = formatDate(item.date_debut)
    if (item.date_fin && item.date_fin !== item.date_debut) {
      dateDisplay += ' - ' + formatDate(item.date_fin)
    }
  } else if (item.created_at) {
    dateDisplay = formatDate(item.created_at)
  }

  // Parser les photos si c'est une chaîne JSON
  let photos = []
  if (item.photos) {
    try {
      photos = typeof item.photos === 'string' ? JSON.parse(item.photos) : item.photos
    } catch (e) {
      photos = []
    }
  }

  return {
    id: item.id,
    title: item.titre || 'Sans titre',
    type: item.type || 'annonce',
    date: dateDisplay,
    lieu: item.lieu || '',
    excerpt: item.texte_affichage || '',
    content: item.texte_detaille || '',
    image: photos.length > 0 ? (photos[0].url || photos[0].preview || photos[0]) : (item.image || null),
    photos: photos,
    statut: item.statut || 'actif'
  }
}

// Formater une date
const formatDate = (dateString) => {
  if (!dateString) return ''
  try {
    const date = new Date(dateString)
    return date.toLocaleDateString('fr-FR', {
      day: 'numeric',
      month: 'long',
      year: 'numeric'
    })
  } catch (e) {
    return dateString
  }
}

// Tronquer le texte
const truncateText = (text, maxLength = 150) => {
  if (!text) return ''
  // Supprimer les balises HTML pour le calcul de longueur
  const plainText = text.replace(/<[^>]*>/g, '')
  if (plainText.length <= maxLength) return text
  return plainText.substring(0, maxLength) + '...'
}

// Articles calculés
const featuredArticle = computed(() => {
  return actualites.value.length > 0 ? formatActualite(actualites.value[0]) : null
})

const otherArticles = computed(() => {
  return actualites.value.slice(1, 5).map(item => formatActualite(item))
})

// Charger les actualités depuis l'API
const loadActualites = async () => {
  loading.value = true
  error.value = null

  try {
    // Création d'une variable aléatoire pour éviter le cache
    const timestamp = Date.now()
    const randomStr = Math.random().toString(36).substring(2, 15)
    
    // URL avec action=list et variable aléatoire
    const url = `${API_URL}?action=latest&limit=4&_=${timestamp}${randomStr}`
    
    console.log('Chargement des actualités depuis :', url)
    
    const response = await fetch(url, {
      method: 'GET',
      headers: {
        'Accept': 'application/json'
      }
    })

    if (!response.ok) {
      throw new Error(`Erreur HTTP: ${response.status}`)
    }

    const data = await response.json()
    console.log('Réponse API :', data)

    if (data.success && Array.isArray(data.data)) {
      // Filtrer seulement les actualités actives
      actualites.value = data.data.filter(item => item.statut === 'PUBLIÉ' || item.statut === 'actif')
      console.log('Actualités chargées :', actualites.value.length)
    } else {
      throw new Error(data.message || 'Format de réponse invalide')
    }

  } catch (err) {
    console.error('Erreur lors du chargement des actualités :', err)
    
    // CORRECTION: On met error a null pour permettre l'affichage du fallback
    error.value = null

    // Fallback : données locales si API échoue
    actualites.value = [
      {
        id: 1,
        titre: "l'Amir à Dakar",
        type: 'evenement',
        date_specifique: '2025-09-11',
        lieu: 'Dakar, Sénégal',
        texte_affichage: 'Cette rencontre a rassemblé les présidents des différentes AEEM pour discuter des enjeux majeurs du mouvement estudiantin musulman en Afrique de l\'Ouest.',
        texte_detaille: 'Cette rencontre a rassemblé les présidents des différentes AEEM pour discuter des enjeux majeurs du mouvement estudiantin musulman en Afrique de l\'Ouest. Des décisions importantes ont été prises concernant la coordination régionale.',
        photos: ['https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758208910/aeemci_photo_1758208905564_facfi.jpeg.jpg'],
        statut: 'actif'
      },
      {
        id: 2,
        titre: 'AEEMCI partenaire au FACFI',
        type: 'evenement',
        date_specifique: '2025-04-23',
        lieu: 'Abidjan',
        texte_affichage: "Le samedi 23 août, l'Amir de l'AEEMCI, Youssouf BAMBA, a représenté l'association lors du Forum Africain de la Culture et de la Foi Islamique (FACFI).",
        texte_detaille: "Le samedi 23 août, l'Amir de l'AEEMCI, Youssouf BAMBA, a représenté l'association lors du Forum Africain de la Culture et de la Foi Islamique (FACFI). Cette participation renforce le positionnement de l'AEEMCI dans le paysage islamique ivoirien.",
        photos: ['https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758208910/aeemci_photo_1758208905564_facfi.jpeg.jpg'],
        statut: 'actif'
      }
    ]
    
    console.log('Fallback activé avec', actualites.value.length, 'actualités')
  } finally {
    loading.value = false
  }
}

// Ouvrir le modal de détail
const openDetail = (article) => {
  window.location.href = `/detail_actualite?id=${article.id}`
}

// Fermer le modal de détail
const closeDetail = () => {
  showDetailModal.value = false
  selectedArticle.value = null
  document.body.style.overflow = ''
}

// Ouvrir une photo en plein écran
const openPhoto = (photo) => {
  selectedPhoto.value = photo
  showPhotoModal.value = true
}

// Fermer la photo
const closePhoto = () => {
  showPhotoModal.value = false
  selectedPhoto.value = null
}

// Charger les actualités au montage du composant
onMounted(() => {
  loadActualites()
})
</script>

<style scoped>
/* ===== SECTION PRINCIPALE ===== */
.actualites {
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

.actualites::before {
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

.header-decoration {
  display: flex;
  gap: 0.5rem;
}

.decoration-dot {
  width: 10px;
  height: 10px;
  background: linear-gradient(135deg, #018404, #fb923c);
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

.decoration-dot:nth-child(2) {
  animation-delay: 0.3s;
}

.decoration-dot:nth-child(3) {
  animation-delay: 0.6s;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); opacity: 0.5; }
  50% { transform: scale(1.3); opacity: 1; }
}

/* ===== LOADING STATE ===== */
.loading-state {
  text-align: center;
  padding: 4rem 2rem;
}

.loading-container {
  display: inline-block;
}

.loading-spinner {
  position: relative;
  width: 80px;
  height: 80px;
  margin: 0 auto 2rem;
}

.spinner-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 4px solid transparent;
  border-top-color: #018404;
  border-radius: 50%;
  animation: spin 1.5s cubic-bezier(0.5, 0, 0.5, 1) infinite;
}

.spinner-ring:nth-child(2) {
  border-top-color: #fb923c;
  animation-delay: -0.5s;
}

.spinner-ring:nth-child(3) {
  border-top-color: #fbbf24;
  animation-delay: -1s;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading-text {
  font-size: 1.1rem;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 1rem;
}

.loading-dots {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
}

.loading-dots span {
  width: 8px;
  height: 8px;
  background: #018404;
  border-radius: 50%;
  animation: dotPulse 1.4s ease-in-out infinite;
}

.loading-dots span:nth-child(2) {
  animation-delay: 0.2s;
}

.loading-dots span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes dotPulse {
  0%, 80%, 100% { transform: scale(0.6); opacity: 0.3; }
  40% { transform: scale(1); opacity: 1; }
}

/* ===== ERROR STATE ===== */
.error-state {
  text-align: center;
  padding: 3rem 2rem;
  background: linear-gradient(135deg, #fef2f2, #fee2e2);
  border: 2px solid #fecaca;
  border-radius: 16px;
  margin-bottom: 2rem;
}

.error-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
  animation: shake 0.5s ease-in-out;
}

@keyframes shake {
  0%, 100% { transform: translateX(0); }
  25% { transform: translateX(-10px); }
  75% { transform: translateX(10px); }
}

.error-message {
  font-size: 1.25rem;
  font-weight: 700;
  color: #dc2626;
  margin-bottom: 0.5rem;
}

.error-details {
  font-size: 0.95rem;
  color: #ef4444;
  margin-bottom: 1.5rem;
}

.btn-retry {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: #dc2626;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn-retry:hover {
  background: #b91c1c;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(220, 38, 38, 0.3);
}

/* ===== NEWS CONTAINER ===== */
.news-container {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

/* ===== FEATURED ARTICLE ===== */
.news-item.featured {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  border-radius: 20px;
  padding: 2rem;
  position: relative;
  overflow: hidden;
  transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
  border: 2px solid rgba(1, 132, 4, 0.1);
  cursor: pointer;
}

.news-item.featured::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(1, 132, 4, 0.05), transparent);
  transition: left 0.8s;
}

.news-item.featured:hover::before {
  left: 100%;
}

.news-item.featured:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 50px rgba(1, 132, 4, 0.15);
  border-color: #018404;
}

.featured-badge {
  position: absolute;
  top: 1.5rem;
  left: 1.5rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: 700;
  font-size: 0.85rem;
  z-index: 10;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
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

.news-content {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  position: relative;
  z-index: 5;
  padding-top: 2rem;
}

.content-header {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.news-title {
  font-size: 1.75rem;
  font-weight: 800;
  color: #1a1a1a;
  line-height: 1.3;
  margin: 0;
}

.news-meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #64748b;
  font-size: 0.9rem;
  font-weight: 600;
}

.meta-item svg {
  color: #018404;
}

.type-badge {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 700;
}

.type-evenement {
  background: rgba(59, 130, 246, 0.1);
  color: #3b82f6;
}

.type-annonce {
  background: rgba(168, 85, 247, 0.1);
  color: #a855f7;
}

.type-activite {
  background: rgba(34, 197, 94, 0.1);
  color: #22c55e;
}

.type-communique {
  background: rgba(249, 115, 22, 0.1);
  color: #f97316;
}

.news-excerpt {
  font-size: 1.05rem;
  line-height: 1.7;
  color: #475569;
}

.event-details {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  padding: 1.25rem;
  border-radius: 12px;
  border-left: 4px solid #018404;
}

.details-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
  color: #018404;
  font-weight: 700;
}

.details-header svg {
  flex-shrink: 0;
}

.details-content {
  font-size: 0.95rem;
  line-height: 1.6;
  color: #475569;
  direction: ltr;
  text-align: left;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.75rem;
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
  align-self: flex-start;
}

.btn-primary {
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  box-shadow: 0 8px 20px rgba(1, 132, 4, 0.3);
}

.btn-primary:hover {
  transform: translateY(-3px) scale(1.02);
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.4);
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

.news-image {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.15);
  height: 100%;
  min-height: 400px;
}

.image-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), rgba(251, 146, 60, 0.1));
  opacity: 0;
  transition: opacity 0.4s ease;
  z-index: 2;
}

.news-item.featured:hover .image-overlay {
  opacity: 1;
}

.img-responsive {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.news-item.featured:hover .img-responsive {
  transform: scale(1.08);
}

.image-gradient {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 50%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.6), transparent);
  z-index: 1;
}

/* ===== OTHER NEWS ===== */
.other-news-section {
  margin-top: 1rem;
}

.other-news-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.other-news-title {
  font-size: 1.5rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0;
}

.header-line {
  flex: 1;
  height: 2px;
  background: linear-gradient(90deg, rgba(1, 132, 4, 0.3), transparent);
  border-radius: 1px;
}

.other-news-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

.other-news-card {
  background: white;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
  border: 1px solid rgba(1, 132, 4, 0.1);
  transition: all 0.4s ease;
  cursor: pointer;
}

.other-news-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.15);
  border-color: #018404;
}

.card-image {
  position: relative;
  height: 180px;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.other-news-card:hover .card-image img {
  transform: scale(1.1);
}

.card-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to bottom, transparent 50%, rgba(0, 0, 0, 0.5));
}

.card-content {
  padding: 1.25rem;
}

.card-type {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 700;
  margin-bottom: 0.75rem;
}

.card-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: #1a1a1a;
  margin: 0 0 0.5rem 0;
  line-height: 1.4;
}

.card-excerpt {
  font-size: 0.9rem;
  color: #64748b;
  line-height: 1.5;
  margin-bottom: 0.75rem;
}

.card-meta {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 0.8rem;
  color: #94a3b8;
}

.card-date {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.card-lieu {
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

/* ===== NO ARTICLES ===== */
.no-articles {
  text-align: center;
  padding: 4rem 2rem;
}

.no-articles-icon {
  font-size: 5rem;
  margin-bottom: 1.5rem;
  opacity: 0.5;
}

.no-articles-text {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 0.5rem;
}

.no-articles-subtext {
  font-size: 1rem;
  color: #64748b;
}

/* ===== VIEW ALL SECTION ===== */
.view-all-section {
  text-align: center;
  margin-top: 2.5rem;
  padding-top: 2rem;
  border-top: 1px solid rgba(1, 132, 4, 0.1);
}

.btn-view-all {
  display: inline-flex;
  align-items: center;
  gap: 1rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), rgba(251, 146, 60, 0.1));
  color: #018404;
  border: 2px solid rgba(1, 132, 4, 0.2);
  padding: 1rem 2rem;
  border-radius: 50px;
  font-weight: 700;
  font-size: 1.05rem;
  text-decoration: none;
  transition: all 0.4s ease;
}

.btn-view-all:hover {
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  border-color: transparent;
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(1, 132, 4, 0.3);
}

.btn-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background: rgba(1, 132, 4, 0.1);
  border-radius: 50%;
  transition: all 0.3s ease;
}

.btn-view-all:hover .btn-arrow {
  background: rgba(255, 255, 255, 0.2);
  transform: translateX(4px);
}

/* ===== MODAL STYLES ===== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.7);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  padding: 2rem;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.modal-container {
  background: white;
  border-radius: 24px;
  max-width: 900px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  animation: slideUp 0.4s ease;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-close {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.9);
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 10;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.modal-close:hover {
  background: #018404;
  color: white;
  transform: rotate(90deg);
}

.modal-image {
  position: relative;
  width: 100%;
  height: 350px;
  overflow: hidden;
  border-radius: 24px 24px 0 0;
}

.modal-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.modal-image-overlay {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 50%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.6), transparent);
}

.modal-body {
  padding: 2rem;
}

.modal-header {
  margin-bottom: 1.5rem;
}

.modal-type {
  display: inline-block;
  padding: 0.35rem 1rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 700;
  margin-bottom: 1rem;
}

.modal-title {
  font-size: 2rem;
  font-weight: 800;
  color: #1a1a1a;
  margin: 0 0 1rem 0;
  line-height: 1.3;
}

.modal-meta {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.modal-meta .meta-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: #64748b;
  font-size: 0.95rem;
  font-weight: 600;
}

.modal-meta .meta-item svg {
  color: #018404;
}

.modal-excerpt {
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  padding: 1.5rem;
  border-radius: 16px;
  margin-bottom: 1.5rem;
  border-left: 4px solid #018404;
}

.modal-excerpt p {
  font-size: 1.1rem;
  line-height: 1.7;
  color: #475569;
  margin: 0;
}

.modal-description {
  margin-bottom: 1.5rem;
}

.modal-description h3 {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1a1a1a;
  margin: 0 0 1rem 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.modal-description h3::before {
  content: '';
  width: 4px;
  height: 24px;
  background: linear-gradient(135deg, #018404, #fb923c);
  border-radius: 2px;
}

.description-content {
  font-size: 1rem;
  line-height: 1.8;
  color: #475569;
  direction: ltr;
  text-align: left;
  unicode-bidi: embed;
}

.modal-gallery {
  margin-top: 1.5rem;
}

.modal-gallery h3 {
  font-size: 1.25rem;
  font-weight: 700;
  color: #1a1a1a;
  margin: 0 0 1rem 0;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.modal-gallery h3::before {
  content: '';
  width: 4px;
  height: 24px;
  background: linear-gradient(135deg, #018404, #fb923c);
  border-radius: 2px;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 1rem;
}

.gallery-item {
  position: relative;
  aspect-ratio: 1;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.gallery-item:hover {
  transform: scale(1.05);
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* ===== PHOTO MODAL ===== */
.photo-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
  padding: 2rem;
  animation: fadeIn 0.3s ease;
}

.photo-modal-image {
  max-width: 90%;
  max-height: 90%;
  object-fit: contain;
  border-radius: 8px;
}

.photo-modal-close {
  position: absolute;
  top: 2rem;
  right: 2rem;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
}

.photo-modal-close:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: rotate(90deg);
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .actualites {
    padding: 1.5rem;
    border-radius: 16px;
  }
  
  .section-title {
    font-size: 1.75rem;
  }
  
  .title-icon {
    font-size: 2rem;
  }
  
  .news-item.featured {
    grid-template-columns: 1fr;
    padding: 1.5rem;
  }
  
  .news-image {
    min-height: 250px;
    order: -1;
  }
  
  .news-title {
    font-size: 1.4rem;
  }
  
  .featured-badge {
    top: 1rem;
    left: 1rem;
    font-size: 0.75rem;
    padding: 0.4rem 0.8rem;
  }
  
  .other-news-grid {
    grid-template-columns: 1fr;
  }
  
  .modal-container {
    margin: 1rem;
    max-height: 85vh;
  }
  
  .modal-image {
    height: 220px;
  }
  
  .modal-body {
    padding: 1.5rem;
  }
  
  .modal-title {
    font-size: 1.5rem;
  }
  
  .modal-meta {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.75rem;
  }
}
</style>
