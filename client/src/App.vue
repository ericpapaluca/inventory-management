<template>
  <div class="app">
    <header class="top-nav">
      <div class="nav-container">
        <div class="logo">
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="subtitle">{{ t('nav.subtitle') }}</span>
        </div>
        <nav class="nav-tabs">
          <router-link to="/" :class="{ active: $route.path === '/' }">
            {{ t('nav.overview') }}
          </router-link>
          <router-link to="/inventory" :class="{ active: $route.path === '/inventory' }">
            {{ t('nav.inventory') }}
          </router-link>
          <router-link to="/orders" :class="{ active: $route.path === '/orders' }">
            {{ t('nav.orders') }}
          </router-link>
          <router-link to="/restocking" :class="{ active: $route.path === '/restocking' }">
            {{ t('nav.restocking') }}
          </router-link>
          <router-link to="/spending" :class="{ active: $route.path === '/spending' }">
            {{ t('nav.finance') }}
          </router-link>
          <router-link to="/demand" :class="{ active: $route.path === '/demand' }">
            {{ t('nav.demandForecast') }}
          </router-link>
          <router-link to="/reports" :class="{ active: $route.path === '/reports' }">
            Reports
          </router-link>
        </nav>
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </header>
    <FilterBar />
    <main class="main-content">
      <router-view />
    </main>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, computed } from 'vue'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)

    // Use mock tasks only (no API calls)
    const tasks = computed(() => {
      return currentUser.value.tasks
    })

    const addTask = (taskData) => {
      const newTask = {
        id: Date.now().toString(),
        ...taskData,
        status: 'pending'
      }
      currentUser.value.tasks.unshift(newTask)
    }

    const deleteTask = (taskId) => {
      const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
      if (index !== -1) {
        currentUser.value.tasks.splice(index, 1)
      }
    }

    const toggleTask = (taskId) => {
      const task = currentUser.value.tasks.find(t => t.id === taskId)
      if (task) {
        task.status = task.status === 'pending' ? 'completed' : 'pending'
      }
    }

    return {
      t,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* ========================================
   INDICIUM AI THEME - DARK MODE
   Based on https://indicium.ai brand
   ======================================== */
:root {
  /* Primary Brand Colors - Blue accent for interactive elements */
  --color-primary: #2563EB;
  --color-primary-light: #3B82F6;
  --color-primary-dark: #1E40AF;

  /* Accent Colors */
  --color-accent-purple: #B4A6F5;
  --color-accent-light-purple: #D4CBFA;
  --color-accent-blue: #2563EB;

  /* Background Colors - Dark theme */
  --bg-primary: #0a0e1a;
  --bg-secondary: #0f1729;
  --bg-tertiary: #1a1f35;
  --bg-nav: #0f1729;
  --bg-card: #1a1f35;
  --bg-card-hover: #1e2537;

  /* Text Colors - Light on dark */
  --text-primary: #FFFFFF;
  --text-secondary: #e5e7eb;
  --text-muted: #94A3B8;
  --text-nav: #FFFFFF;
  --text-on-primary: #FFFFFF;

  /* Border Colors - Subtle dark borders */
  --border-primary: #2d3748;
  --border-secondary: #374151;
  --border-accent: #2563EB;

  /* Status Colors */
  --color-success: #10B981;
  --color-success-bg: #064e3b;
  --color-warning: #F59E0B;
  --color-warning-bg: #78350f;
  --color-danger: #EF4444;
  --color-danger-bg: #7f1d1d;
  --color-info: #2563EB;
  --color-info-bg: #1e3a8a;

  /* Gradients */
  --gradient-primary: linear-gradient(135deg, #2563EB 0%, #3B82F6 100%);
  --gradient-accent: linear-gradient(135deg, #B4A6F5 0%, #2563EB 100%);
  --gradient-nav: linear-gradient(90deg, #0f1729 0%, #1a1f35 100%);

  /* Shadows - Darker shadows for dark theme */
  --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.4);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.5);
  --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.6);
  --shadow-button: 0 2px 8px rgba(37, 99, 235, 0.5);

  /* Typography */
  --font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-family);
  background: var(--bg-secondary);
  color: var(--text-primary);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: var(--bg-secondary);
}

/* ========================================
   TOP NAVIGATION - Indicium AI Dark Style
   ======================================== */
.top-nav {
  background: var(--bg-nav);
  border-bottom: 1px solid var(--border-primary);
  box-shadow: var(--shadow-md);
  position: sticky;
  top: 0;
  z-index: 100;
}

.nav-container {
  max-width: 1600px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  padding: 0 2rem;
  height: 68px;
}

.nav-container > .nav-tabs {
  margin-left: auto;
  margin-right: 1rem;
}

.nav-container > .language-switcher {
  margin-right: 1rem;
}

.logo {
  display: flex;
  align-items: baseline;
  gap: 0.75rem;
  position: relative;
}

.logo h1 {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-nav);
  letter-spacing: -0.025em;
  position: relative;
}

.logo h1::after {
  content: 'AI';
  position: absolute;
  top: -4px;
  right: -24px;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-accent-light-purple);
  letter-spacing: 0.05em;
}

.subtitle {
  font-size: 0.813rem;
  color: rgba(255, 255, 255, 0.7);
  font-weight: 400;
  padding-left: 0.75rem;
  border-left: 1px solid rgba(255, 255, 255, 0.2);
}

.nav-tabs {
  display: flex;
  gap: 0.5rem;
}

.nav-tabs a {
  padding: 0.625rem 1.25rem;
  color: rgba(255, 255, 255, 0.85);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.938rem;
  border-radius: 6px;
  transition: all 0.2s ease;
  position: relative;
}

.nav-tabs a:hover {
  color: var(--text-nav);
  background: rgba(255, 255, 255, 0.1);
}

.nav-tabs a.active {
  color: var(--text-nav);
  background: var(--color-primary);
  box-shadow: var(--shadow-button);
}

/* ========================================
   MAIN CONTENT
   ======================================== */
.main-content {
  flex: 1;
  max-width: 1600px;
  width: 100%;
  margin: 0 auto;
  padding: 2rem 2rem;
}

.page-header {
  margin-bottom: 2rem;
}

.page-header h2 {
  font-size: 2rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 0.5rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--text-secondary);
  font-size: 0.938rem;
}

/* ========================================
   STATS GRID
   ======================================== */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: var(--bg-card);
  padding: 1.5rem;
  border-radius: 8px;
  border: 1px solid var(--border-primary);
  transition: all 0.25s ease;
  position: relative;
  box-shadow: var(--shadow-sm);
}

.stat-card:hover {
  border-color: var(--border-secondary);
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.stat-label {
  color: var(--text-secondary);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.75rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: var(--color-warning);
}

.stat-card.success .stat-value {
  color: var(--color-success);
}

.stat-card.danger .stat-value {
  color: var(--color-danger);
}

.stat-card.info .stat-value {
  color: var(--color-info);
}

/* ========================================
   CARDS
   ======================================== */
.card {
  background: var(--bg-card);
  border-radius: 8px;
  padding: 1.5rem;
  border: 1px solid var(--border-primary);
  margin-bottom: 1.5rem;
  box-shadow: var(--shadow-sm);
  transition: all 0.25s ease;
}

.card:hover {
  box-shadow: var(--shadow-md);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.25rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid var(--border-primary);
}

.card-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.025em;
}

/* ========================================
   TABLES
   ======================================== */
.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--bg-tertiary);
  border-top: 1px solid var(--border-primary);
  border-bottom: 2px solid var(--border-primary);
}

th {
  text-align: left;
  padding: 0.875rem 1rem;
  font-weight: 600;
  color: var(--text-muted);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.875rem 1rem;
  border-top: 1px solid var(--border-primary);
  color: var(--text-primary);
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--bg-card-hover);
}

/* ========================================
   BADGES
   ======================================== */
.badge {
  display: inline-block;
  padding: 0.375rem 0.875rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: var(--color-success-bg);
  color: #34d399;
}

.badge.warning {
  background: var(--color-warning-bg);
  color: #fbbf24;
}

.badge.danger {
  background: var(--color-danger-bg);
  color: #f87171;
}

.badge.info {
  background: var(--color-info-bg);
  color: #60a5fa;
}

.badge.increasing {
  background: var(--color-success-bg);
  color: #34d399;
}

.badge.decreasing {
  background: var(--color-danger-bg);
  color: #f87171;
}

.badge.stable {
  background: #4c1d95;
  color: #c4b5fd;
}

.badge.high {
  background: var(--color-danger-bg);
  color: #f87171;
}

.badge.medium {
  background: var(--color-warning-bg);
  color: #fbbf24;
}

.badge.low {
  background: var(--color-info-bg);
  color: #60a5fa;
}

/* ========================================
   LOADING & ERROR STATES
   ======================================== */
.loading {
  text-align: center;
  padding: 3rem;
  color: var(--text-muted);
  font-size: 0.938rem;
}

.error {
  background: var(--color-danger-bg);
  border: 1px solid #7f1d1d;
  color: #f87171;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}

/* ========================================
   SCROLLBAR STYLING
   ======================================== */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: var(--bg-primary);
}

::-webkit-scrollbar-thumb {
  background: var(--border-secondary);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: var(--color-primary);
}
</style>
