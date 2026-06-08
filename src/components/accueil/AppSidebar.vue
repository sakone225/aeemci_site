<template>
  <div class="sidebar">
    <!-- Widget Opportunités -->
    <div class="sidebar-widget animate-fade-in">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">💼</div>
          <h3 class="widget-title">
            <span class="highlight">O</span>pportunités
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <!-- Banner publicitaire -->
        <a href="https://agenceemploijeunes.ci/" target="_blank" class="promo-banner">
          <div class="banner-overlay">
            <div class="banner-icon">🎯</div>
            <span class="banner-text">Visitez-nous</span>
          </div>
          <img 
            src="../../assets/pub1.jpg" 
            alt="Publicité AEEMCI" 
            class="banner-image"
          />
        </a>

        <div class="opportunities-list">
          <div 
            class="opportunity-card"
            v-for="(opportunity, index) in opportunities" 
            :key="opportunity.id"
            :style="{ animationDelay: `${index * 0.1}s` }"
          >
            <div class="opportunity-icon">{{ opportunity.icon }}</div>
            <div class="opportunity-content">
              <h4 class="opportunity-title">{{ opportunity.title }}</h4>
              <p class="opportunity-description">{{ opportunity.description }}</p>
              <a 
                :href="opportunity.id === 1 ? '/cv' : '#'" 
                class="opportunity-btn"
                :class="{ 'btn-special': opportunity.id === 1 }"
              >
                <span>{{ opportunity.action }}</span>
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Widget Liens Utiles -->
    <div class="sidebar-widget animate-fade-in" style="animation-delay: 0.1s;">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">🔗</div>
          <h3 class="widget-title">
            <span class="highlight">L</span>iens Utiles
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <div class="links-list">
          <div 
            class="link-card"
            v-for="(link, index) in usefulLinks" 
            :key="link.id"
            :style="{ animationDelay: `${index * 0.1}s` }"
          >
            <div class="link-icon">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/>
                <path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>
              </svg>
            </div>
            <div class="link-content">
              <h4 class="link-title">{{ link.title }}</h4>
              <a 
                :href="link.url" 
                target="_blank"
                class="link-btn"
              >
                <span>Consulter</span>
                <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/>
                  <polyline points="15 3 21 3 21 9"/>
                  <line x1="10" y1="14" x2="21" y2="3"/>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Widget Calendrier -->
    <div class="sidebar-widget animate-fade-in" style="animation-delay: 0.2s;">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">📅</div>
          <h3 class="widget-title">
            <span class="highlight">C</span>alendrier
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <div class="mini-calendar">
          <div class="calendar-header">
            <button @click="changeMonth(-1)" class="calendar-nav">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <polyline points="15 18 9 12 15 6"/>
              </svg>
            </button>
            <div class="current-month">
              <div class="month-name">{{ currentMonthName }}</div>
              <div class="month-year">{{ currentYear }}</div>
            </div>
            <button @click="changeMonth(1)" class="calendar-nav">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <polyline points="9 18 15 12 9 6"/>
              </svg>
            </button>
          </div>
          
          <div class="calendar-days">
            <div v-for="day in ['D', 'L', 'M', 'M', 'J', 'V', 'S']" :key="day" class="day-name">
              {{ day }}
            </div>
          </div>
          
          <div class="calendar-dates">
            <div 
              v-for="date in calendarDates" 
              :key="date.day + '-' + date.currentMonth" 
              :class="[
                'calendar-date', 
                { 'other-month': !date.currentMonth },
                { 'today': date.isToday },
                { 'has-event': date.hasEvent }
              ]"
              @click="date.hasEvent ? showEvent(date) : null"
            >
              <span class="date-number">{{ date.day }}</span>
              <span v-if="date.hasEvent" class="event-dot"></span>
            </div>
          </div>
          
          <transition name="event-fade">
            <div v-if="selectedEvent" class="calendar-event">
              <div class="event-icon">📌</div>
              <div class="event-info">
                <h5 class="event-title">{{ selectedEvent.title }}</h5>
                <p class="event-time">{{ selectedEvent.time }}</p>
              </div>
              <a href="#" class="event-link">
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                  <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
              </a>
            </div>
          </transition>
        </div>
      </div>
    </div>
    
    <!-- Widget Hadith du jour -->
    <div class="sidebar-widget animate-fade-in" style="animation-delay: 0.3s;">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">📖</div>
          <h3 class="widget-title">
            <span class="highlight">H</span>adith du jour
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <div class="hadith-container">
          <div class="hadith-quote-icon">❝</div>
          <div class="hadith-text">
            <p>{{ currentHadith.text }}</p>
          </div>
          <div class="hadith-source">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/>
              <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>
            </svg>
            <span>{{ currentHadith.source }}</span>
          </div>
          <button @click="changeHadith" class="hadith-btn">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="23 4 23 10 17 10"/>
              <path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/>
            </svg>
            <span>Nouveau hadith</span>
          </button>
        </div>
      </div>
    </div>
    
    <!-- Widget Suivez-nous -->
    <div class="sidebar-widget animate-fade-in" style="animation-delay: 0.4s;">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">🌐</div>
          <h3 class="widget-title">
            <span class="highlight">S</span>uivez-nous
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <div class="social-links">
          <a 
            :href="social.url" 
            target="_blank"
            class="social-card"
            v-for="(social, index) in socialLinks" 
            :key="social.name"
            :style="{ animationDelay: `${index * 0.05}s` }"
          >
            <div class="social-icon-wrapper">
              <img :src="social.icon" :alt="social.name" class="social-icon-img" />
              <div class="social-glow"></div>
            </div>
            <span class="social-name">{{ social.name }}</span>
            <div class="social-arrow">
              <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
            </div>
          </a>
        </div>
      </div>
    </div>
    
    <!-- Widget Témoignages -->
    <div class="sidebar-widget animate-fade-in" style="animation-delay: 0.5s;">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">💬</div>
          <h3 class="widget-title">
            <span class="highlight">T</span>émoignages
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <div class="testimonial-wrapper">
          <div class="testimonial-slider" ref="testimonialSlider">
            <div 
              class="testimonial-slide" 
              v-for="(testimonial, index) in testimonials" 
              :key="index"
            >
              <div class="testimonial-content">
                <div class="testimonial-quote-mark">❝</div>
                <p class="testimonial-text">{{ testimonial.text }}</p>
                <div class="testimonial-author">
                  <div class="author-avatar">
                    <img :src="testimonial.avatar" alt="Avatar" />
                    <div class="avatar-ring"></div>
                  </div>
                  <div class="author-info">
                    <div class="author-name">{{ testimonial.name }}</div>
                    <div class="author-role">{{ testimonial.role }}</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          
          <div class="testimonial-navigation">
            <button @click="prevTestimonial" class="testimonial-nav-btn">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <polyline points="15 18 9 12 15 6"/>
              </svg>
            </button>
            
            <div class="testimonial-dots">
              <span 
                v-for="(_, index) in testimonials" 
                :key="index" 
                :class="['testimonial-dot', { active: currentTestimonial === index }]"
                @click="setTestimonial(index)"
              ></span>
            </div>
            
            <button @click="nextTestimonial" class="testimonial-nav-btn">
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <polyline points="9 18 15 12 9 6"/>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <!-- Widget Newsletter -->
    <div class="sidebar-widget animate-fade-in" style="animation-delay: 0.6s;">
      <div class="widget-header">
        <div class="header-content">
          <div class="header-icon">✉️</div>
          <h3 class="widget-title">
            <span class="highlight">N</span>ewsletter
          </h3>
        </div>
        <div class="header-decoration"></div>
      </div>
      
      <div class="widget-content">
        <div class="newsletter">
          <div class="newsletter-icon">📬</div>
          <p class="newsletter-text">
            Abonnez-vous pour recevoir nos dernières actualités et événements
          </p>
          <form @submit.prevent="subscribeNewsletter" class="newsletter-form">
            <div class="form-group">
              <div class="input-wrapper">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="input-icon">
                  <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                  <polyline points="22,6 12,13 2,6"/>
                </svg>
                <input 
                  type="email" 
                  v-model="newsletterEmail" 
                  placeholder="votre@email.com" 
                  required 
                  class="form-input"
                />
              </div>
            </div>
            <button type="submit" class="newsletter-btn">
              <span>S'abonner maintenant</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
              <div class="btn-shine"></div>
            </button>
          </form>
          <div v-if="newsletterSuccess" class="newsletter-success">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <polyline points="20 6 9 17 4 12"/>
            </svg>
            <span>Inscription réussie !</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const newsletterEmail = ref('')
const newsletterSuccess = ref(false)
const currentTestimonial = ref(0)
const currentMonth = ref(new Date().getMonth())
const currentYear = ref(new Date().getFullYear())
const selectedEvent = ref(null)
const currentHadithIndex = ref(0)

// Opportunities
const opportunities = ref([
  {
    id: 1,
    icon: '💼',
    title: 'Stages et emplois',
    description: 'Déposez votre CV pour profiter des offres adaptées à votre profil.',
    action: 'Déposer mon CV'
  },
  {
    id: 2,
    icon: '🎓',
    title: 'Bourses d\'étude',
    description: 'Découvrez les opportunités de bourses disponibles.',
    action: 'Consulter'
  },
  {
    id: 3,
    icon: '🤝',
    title: 'Rendez-vous sociaux',
    description: 'Participez à nos actions humanitaires et sociales.',
    action: 'Rejoindre'
  }
])

// Useful Links
const usefulLinks = ref([
  {
    id: 1,
    title: 'Ministère de la Promotion de la Jeunesse',
    url: 'http://jeunesse.gouv.ci'
  },
  {
    id: 2,
    title: 'Ministère de l\'Enseignement Supérieur',
    url: 'http://www.enseignement.gouv.ci'
  },
  {
    id: 3,
    title: 'Ministère de l\'Enseignement Technique',
    url: 'http://www.gouv.ci'
  }
])

// Hadiths
const hadiths = ref([
  {
    text: "Les actes ne valent que par leurs intentions, et la personne obtient ce qu'elle a eu comme intention.",
    source: "Rapporté par Al-Bukhari et Muslim"
  },
  {
    text: "Nul d'entre vous n'est véritablement croyant tant qu'il n'aime pas pour son frère ce qu'il aime pour lui-même.",
    source: "Rapporté par Al-Bukhari et Muslim"
  },
  {
    text: "Quiconque croit en Allah et au Jour dernier, qu'il dise du bien ou qu'il se taise.",
    source: "Rapporté par Al-Bukhari et Muslim"
  },
  {
    text: "La bonté est le bon caractère, et le péché est ce qui agite ton âme et que tu n'aimerais pas que les gens découvrent.",
    source: "Rapporté par Muslim"
  }
])

const currentHadith = computed(() => hadiths.value[currentHadithIndex.value])

// Social links
const socialLinks = ref([
  { 
    name: 'Facebook', 
    url: 'https://facebook.com/aeemci',
    icon: 'https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758210636/aeemci_photo_1758210635353_facebook-scalable-vector-graphics-icon-facebook-logo-png-b2bd60751e410d1a8e8c60a1a74d6f99.png.png' 
  },
  { 
    name: 'Twitter', 
    url: 'https://twitter.com/aeemci',
    icon: 'https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758210771/aeemci_photo_1758210770186_6d8746f8-2192-44c6-81cc-c311b644dd5e.jpeg.jpg' 
  },
  { 
    name: 'WhatsApp', 
    url: 'https://wa.me/aeemci',
    icon: 'https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758210806/aeemci_photo_1758210804708_whatsapp-application-software-message-icon-whatsapp-logo-png-b5e77839959b29a157e7c7ff89f46dd1.png.png' 
  },
  { 
    name: 'YouTube', 
    url: 'https://youtube.com/aeemci',
    icon: 'https://res.cloudinary.com/r-sidence-meubl-e/image/upload/v1758210741/aeemci_photo_1758210739729_youtube-logo-youtube-2ff53c4ad1e285d1c6c2e11e6dbfe171.png.png' 
  }
])

// Testimonials
const testimonials = ref([
  {
    text: "L'AEEMCI a changé ma vie. J'ai pu développer mes compétences en leadership tout en renforçant ma foi.",
    name: "Aminata Koné",
    role: "Ancienne membre, Promotion 2018",
    avatar: "https://images.unsplash.com/photo-1494790108755-2616b612b786?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=100&q=80"
  },
  {
    text: "Grâce aux formations de l'AEEMCI, j'ai pu concilier mes études universitaires avec une solide éducation islamique.",
    name: "Ibrahim Touré",
    role: "Étudiant en médecine",
    avatar: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=100&q=80"
  },
  {
    text: "Les activités sociales de l'AEEMCI m'ont permis de contribuer au bien-être de ma communauté tout en m'épanouissant.",
    name: "Fatima Diallo",
    role: "Bénévole active",
    avatar: "https://images.unsplash.com/photo-1438761681033-6461ffad8d80?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=100&q=80"
  }
])

// Calendar
const currentMonthName = computed(() => {
  const months = ['Janvier', 'Février', 'Mars', 'Avril', 'Mai', 'Juin', 'Juillet', 'Août', 'Septembre', 'Octobre', 'Novembre', 'Décembre']
  return months[currentMonth.value]
})

const calendarDates = computed(() => {
  const today = new Date()
  const firstDay = new Date(currentYear.value, currentMonth.value, 1)
  const lastDay = new Date(currentYear.value, currentMonth.value + 1, 0)
  const daysInMonth = lastDay.getDate()
  const startingDay = firstDay.getDay()
  
  const events = [
    { day: 10, title: 'Réunion du bureau', time: '14h00' },
    { day: 15, title: 'Conférence', time: '18h30' },
    { day: 22, title: 'Formation', time: '09h00' }
  ]
  
  const dates = []
  
  // Previous month days
  const prevMonthLastDay = new Date(currentYear.value, currentMonth.value, 0).getDate()
  for (let i = startingDay - 1; i >= 0; i--) {
    dates.push({
      day: prevMonthLastDay - i,
      currentMonth: false,
      isToday: false,
      hasEvent: false
    })
  }
  
  // Current month days
  for (let i = 1; i <= daysInMonth; i++) {
    const isToday = i === today.getDate() && currentMonth.value === today.getMonth() && currentYear.value === today.getFullYear()
    const event = events.find(e => e.day === i)
    
    dates.push({
      day: i,
      currentMonth: true,
      isToday,
      hasEvent: !!event,
      event: event
    })
  }
  
  // Next month days
  const remainingDays = 42 - dates.length
  for (let i = 1; i <= remainingDays; i++) {
    dates.push({
      day: i,
      currentMonth: false,
      isToday: false,
      hasEvent: false
    })
  }
  
  return dates
})

// Methods
const subscribeNewsletter = () => {
  newsletterSuccess.value = true
  setTimeout(() => {
    newsletterEmail.value = ''
    newsletterSuccess.value = false
  }, 3000)
}

const changeMonth = (direction) => {
  let newMonth = currentMonth.value + direction
  
  if (newMonth < 0) {
    newMonth = 11
    currentYear.value--
  } else if (newMonth > 11) {
    newMonth = 0
    currentYear.value++
  }
  
  currentMonth.value = newMonth
  selectedEvent.value = null
}

const showEvent = (date) => {
  if (date.event) {
    selectedEvent.value = date.event
  }
}

const changeHadith = () => {
  currentHadithIndex.value = (currentHadithIndex.value + 1) % hadiths.value.length
}

const setTestimonial = (index) => {
  currentTestimonial.value = index
  updateTestimonialSlider()
}

const prevTestimonial = () => {
  currentTestimonial.value = (currentTestimonial.value - 1 + testimonials.value.length) % testimonials.value.length
  updateTestimonialSlider()
}

const nextTestimonial = () => {
  currentTestimonial.value = (currentTestimonial.value + 1) % testimonials.value.length
  updateTestimonialSlider()
}

const updateTestimonialSlider = () => {
  const slider = document.querySelector('.testimonial-slider')
  if (slider) {
    slider.style.transform = `translateX(-${currentTestimonial.value * 100}%)`
  }
}

let testimonialInterval

const startTestimonialSlider = () => {
  testimonialInterval = setInterval(() => {
    nextTestimonial()
  }, 5000)
}

onMounted(() => {
  startTestimonialSlider()
  updateTestimonialSlider()
  
  setTimeout(() => {
    document.querySelectorAll('.sidebar-widget').forEach(el => {
      el.classList.add('animate-visible')
    })
  }, 100)
})

onBeforeUnmount(() => {
  if (testimonialInterval) {
    clearInterval(testimonialInterval)
  }
})
</script>

<style scoped>
/* ===== SIDEBAR ===== */
.sidebar {
  flex: 0 0 calc(33.333% - 0.6rem);
  width: calc(33.333% - 0.6rem);
}

/* ===== WIDGETS ===== */
.sidebar-widget {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 
    0 4px 20px rgba(0, 0, 0, 0.08),
    0 2px 8px rgba(1, 132, 4, 0.05);
  border: 1px solid rgba(1, 132, 4, 0.1);
  margin-bottom: 1.5rem;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
}

.sidebar-widget::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: linear-gradient(90deg, #018404, #fb923c, #fbbf24);
  opacity: 0;
  transition: opacity 0.3s;
}

.sidebar-widget:hover::before {
  opacity: 1;
}

.sidebar-widget:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(1, 132, 4, 0.15);
}

.sidebar-widget.animate-visible {
  opacity: 1;
  transform: translateY(0);
}

/* Widget Header */
.widget-header {
  background: linear-gradient(135deg, #018404, #016a03);
  padding: 1rem 1.25rem;
  position: relative;
  overflow: hidden;
}

.header-decoration {
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.1), transparent 70%);
  pointer-events: none;
}

.header-content {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  position: relative;
  z-index: 1;
}

.header-icon {
  font-size: 1.5rem;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2));
}

.widget-title {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 800;
  color: white;
}

.highlight {
  color: #fbbf24;
  font-weight: 900;
}

.widget-content {
  padding: 1.25rem;
}

/* ===== PROMO BANNER ===== */
.promo-banner {
  position: relative;
  display: block;
  border-radius: 12px;
  overflow: hidden;
  margin-bottom: 1.25rem;
  border: 2px solid rgba(1, 132, 4, 0.2);
  transition: all 0.3s ease;
}

.promo-banner:hover {
  transform: scale(1.02);
  border-color: #018404;
  box-shadow: 0 8px 20px rgba(1, 132, 4, 0.2);
}

.banner-image {
  width: 100%;
  display: block;
  transition: transform 0.6s ease;
}

.promo-banner:hover .banner-image {
  transform: scale(1.05);
}

.banner-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(to top, rgba(0, 0, 0, 0.7), transparent);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.promo-banner:hover .banner-overlay {
  opacity: 1;
}

.banner-icon {
  font-size: 2rem;
}

.banner-text {
  color: white;
  font-weight: 700;
  font-size: 1.1rem;
}

/* ===== OPPORTUNITIES ===== */
.opportunities-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.opportunity-card {
  display: flex;
  gap: 1rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  padding: 1rem;
  border-radius: 12px;
  border: 2px solid rgba(1, 132, 4, 0.1);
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

.opportunity-card:hover {
  transform: translateX(4px);
  border-color: #018404;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.1);
}

.opportunity-icon {
  font-size: 2rem;
  flex-shrink: 0;
}

.opportunity-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.opportunity-title {
  margin: 0;
  font-size: 0.95rem;
  font-weight: 800;
  color: #1a1a1a;
}

.opportunity-description {
  margin: 0;
  font-size: 0.85rem;
  line-height: 1.5;
  color: #64748b;
}

.opportunity-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: #018404;
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 700;
  text-decoration: none;
  align-self: flex-start;
  transition: all 0.3s ease;
}

.opportunity-btn:hover {
  background: #016a03;
  transform: translateX(4px);
}

.opportunity-btn.btn-special {
  background: linear-gradient(135deg, #f69405, #fb923c);
}

.opportunity-btn.btn-special:hover {
  background: linear-gradient(135deg, #fb923c, #f69405);
}

/* ===== LINKS ===== */
.links-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.link-card {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  background: white;
  border: 2px solid rgba(1, 132, 4, 0.1);
  border-radius: 12px;
  transition: all 0.3s ease;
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

.link-card:hover {
  border-color: #018404;
  transform: translateX(4px);
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.1);
}

.link-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.1), rgba(251, 146, 60, 0.1));
  border-radius: 8px;
  color: #018404;
  flex-shrink: 0;
}

.link-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.link-title {
  margin: 0;
  font-size: 0.85rem;
  font-weight: 700;
  color: #1a1a1a;
  line-height: 1.4;
}

.link-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  color: #018404;
  font-size: 0.8rem;
  font-weight: 700;
  text-decoration: none;
  transition: all 0.3s ease;
}

.link-btn:hover {
  color: #016a03;
  transform: translateX(4px);
}

/* ===== CALENDAR ===== */
.mini-calendar {
  font-size: 0.85rem;
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding: 0.75rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  border-radius: 12px;
}

.calendar-nav {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: white;
  border: 2px solid rgba(1, 132, 4, 0.2);
  border-radius: 8px;
  color: #018404;
  cursor: pointer;
  transition: all 0.3s ease;
}

.calendar-nav:hover {
  background: #018404;
  border-color: #018404;
  color: white;
  transform: scale(1.1);
}

.current-month {
  text-align: center;
}

.month-name {
  font-size: 1rem;
  font-weight: 800;
  color: #1a1a1a;
}

.month-year {
  font-size: 0.8rem;
  color: #64748b;
  font-weight: 600;
}

.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 0.25rem;
  margin-bottom: 0.5rem;
}

.day-name {
  text-align: center;
  font-weight: 800;
  font-size: 0.75rem;
  color: #018404;
  padding: 0.5rem 0;
}

.calendar-dates {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 0.25rem;
  margin-bottom: 1rem;
}

.calendar-date {
  position: relative;
  text-align: center;
  padding: 0.6rem 0;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.calendar-date:hover {
  background: rgba(1, 132, 4, 0.1);
}

.calendar-date.other-month {
  color: #cbd5e1;
}

.calendar-date.today {
  background: linear-gradient(135deg, #018404, #016a03);
  color: white;
  font-weight: 800;
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
}

.calendar-date.has-event {
  background: linear-gradient(135deg, rgba(251, 146, 60, 0.1), rgba(251, 191, 36, 0.1));
  font-weight: 700;
  color: #fb923c;
}

.event-dot {
  position: absolute;
  bottom: 4px;
  left: 50%;
  transform: translateX(-50%);
  width: 4px;
  height: 4px;
  background: #fb923c;
  border-radius: 50%;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: translateX(-50%) scale(1); }
  50% { transform: translateX(-50%) scale(1.3); }
}

.calendar-event {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 1rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.05), rgba(251, 146, 60, 0.05));
  border-radius: 12px;
  border: 2px solid rgba(1, 132, 4, 0.2);
}

.event-icon {
  font-size: 1.5rem;
}

.event-info {
  flex: 1;
}

.event-title {
  margin: 0 0 0.25rem 0;
  font-size: 0.9rem;
  font-weight: 800;
  color: #1a1a1a;
}

.event-time {
  margin: 0;
  font-size: 0.8rem;
  color: #64748b;
  font-weight: 600;
}

.event-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: #018404;
  border-radius: 8px;
  color: white;
  transition: all 0.3s ease;
}

.event-link:hover {
  background: #016a03;
  transform: scale(1.1) rotate(5deg);
}

.event-fade-enter-active,
.event-fade-leave-active {
  transition: all 0.3s ease;
}

.event-fade-enter-from,
.event-fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* ===== HADITH ===== */
.hadith-container {
  position: relative;
  padding: 1.5rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  border-radius: 12px;
  border: 2px solid rgba(1, 132, 4, 0.1);
}

.hadith-quote-icon {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  font-size: 3rem;
  color: rgba(1, 132, 4, 0.1);
  font-weight: 900;
}

.hadith-text {
  margin-bottom: 1rem;
  position: relative;
  z-index: 1;
}

.hadith-text p {
  margin: 0;
  font-size: 0.95rem;
  line-height: 1.7;
  font-style: italic;
  color: #475569;
}

.hadith-source {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
  color: #64748b;
  font-weight: 600;
  margin-bottom: 1rem;
}

.hadith-source svg {
  color: #018404;
}

.hadith-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: #018404;
  color: white;
  padding: 0.6rem 1.25rem;
  border: none;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
}

.hadith-btn:hover {
  background: #016a03;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(1, 132, 4, 0.3);
}

/* ===== SOCIAL LINKS ===== */
.social-links {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}

.social-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem;
  background: white;
  border: 2px solid rgba(1, 132, 4, 0.1);
  border-radius: 12px;
  text-decoration: none;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  animation: slideInUp 0.6s ease-out forwards;
  opacity: 0;
}

.social-card:hover {
  transform: translateY(-4px);
  border-color: #018404;
  box-shadow: 0 8px 20px rgba(1, 132, 4, 0.15);
}

.social-icon-wrapper {
  position: relative;
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.social-icon-img {
  width: 48px;
  height: 48px;
  object-fit: contain;
  position: relative;
  z-index: 2;
  transition: transform 0.3s ease;
}

.social-card:hover .social-icon-img {
  transform: scale(1.1) rotate(5deg);
}

.social-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(1, 132, 4, 0.2), transparent 70%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.social-card:hover .social-glow {
  opacity: 1;
  animation: glow-pulse 2s ease-in-out infinite;
}

@keyframes glow-pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}

.social-name {
  font-size: 0.85rem;
  font-weight: 700;
  color: #1a1a1a;
}

.social-arrow {
  color: #018404;
  opacity: 0;
  transform: translateX(-4px);
  transition: all 0.3s ease;
}

.social-card:hover .social-arrow {
  opacity: 1;
  transform: translateX(0);
}

/* ===== TESTIMONIALS ===== */
.testimonial-wrapper {
  position: relative;
}

.testimonial-slider {
  display: flex;
  transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
  margin-bottom: 1rem;
}

.testimonial-slide {
  flex: 0 0 100%;
  min-width: 100%;
}

.testimonial-content {
  position: relative;
  padding: 1.5rem;
  background: linear-gradient(135deg, rgba(1, 132, 4, 0.02), rgba(251, 146, 60, 0.02));
  border-radius: 12px;
  border: 2px solid rgba(1, 132, 4, 0.1);
}

.testimonial-quote-mark {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  font-size: 3rem;
  color: rgba(1, 132, 4, 0.1);
  font-weight: 900;
}

.testimonial-text {
  margin: 0 0 1.25rem 0;
  font-size: 0.9rem;
  line-height: 1.7;
  font-style: italic;
  color: #475569;
  position: relative;
  z-index: 1;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.author-avatar {
  position: relative;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  overflow: hidden;
}

.author-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.avatar-ring {
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  border: 2px solid #018404;
  border-radius: 50%;
  animation: rotate 3s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.author-info {
  flex: 1;
}

.author-name {
  font-size: 0.9rem;
  font-weight: 800;
  color: #1a1a1a;
  margin-bottom: 0.25rem;
}

.author-role {
  font-size: 0.8rem;
  color: #64748b;
  font-weight: 600;
}

.testimonial-navigation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
}

.testimonial-nav-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  background: white;
  border: 2px solid rgba(1, 132, 4, 0.2);
  border-radius: 8px;
  color: #018404;
  cursor: pointer;
  transition: all 0.3s ease;
}

.testimonial-nav-btn:hover {
  background: #018404;
  border-color: #018404;
  color: white;
  transform: scale(1.1);
}

.testimonial-dots {
  display: flex;
  gap: 0.5rem;
}

.testimonial-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(1, 132, 4, 0.2);
  cursor: pointer;
  transition: all 0.3s ease;
}

.testimonial-dot.active {
  background: #018404;
  transform: scale(1.3);
}

/* ===== NEWSLETTER ===== */
.newsletter {
  text-align: center;
}

.newsletter-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.newsletter-text {
  margin: 0 0 1.25rem 0;
  font-size: 0.9rem;
  line-height: 1.6;
  color: #475569;
}

.newsletter-form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.form-group {
  position: relative;
}

.input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.input-icon {
  position: absolute;
  left: 1rem;
  color: #94a3b8;
  z-index: 1;
}

.form-input {
  width: 100%;
  padding: 0.75rem 1rem 0.75rem 2.75rem;
  border: 2px solid rgba(1, 132, 4, 0.2);
  border-radius: 12px;
  font-size: 0.9rem;
  transition: all 0.3s ease;
  background: white;
}

.form-input:focus {
  outline: none;
  border-color: #018404;
  box-shadow: 0 0 0 4px rgba(1, 132, 4, 0.1);
}

.newsletter-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.75rem;
  background: linear-gradient(135deg, #fbbf24, #fb923c);
  color: white;
  padding: 0.875rem 1.5rem;
  border: none;
  border-radius: 12px;
  font-size: 0.9rem;
  font-weight: 800;
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  position: relative;
  overflow: hidden;
  box-shadow: 0 6px 16px rgba(251, 146, 60, 0.3);
}

.newsletter-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(251, 146, 60, 0.4);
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

.newsletter-btn:hover .btn-shine {
  left: 100%;
}

.newsletter-success {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.75rem;
  background: linear-gradient(135deg, rgba(34, 197, 94, 0.1), rgba(22, 163, 74, 0.1));
  border: 2px solid rgba(34, 197, 94, 0.3);
  border-radius: 12px;
  color: #16a34a;
  font-weight: 700;
  font-size: 0.9rem;
  margin-top: 0.75rem;
  animation: slideInUp 0.5s ease-out;
}

/* ===== ANIMATIONS ===== */
.animate-fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 992px) {
  .sidebar {
    flex: 0 0 100%;
    width: 100%;
  }
}

@media (max-width: 576px) {
  .social-links {
    grid-template-columns: 1fr;
  }
  
  .widget-content {
    padding: 1rem;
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