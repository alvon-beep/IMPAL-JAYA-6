<script setup>
import { ref, computed, onMounted, onBeforeUnmount, watch } from 'vue';
import AppIcon from '../../components/common/AppIcon.vue';
import { fetchAdminDashboard, fetchAdminProfil } from './adminApi';
import { userProfileStore } from '../auth/authStore';
import AdminToast from './components/AdminToast.vue';
import AdminDashboardView from './views/AdminDashboardView.vue';
import AdminAqiMonitorView from './views/AdminAqiMonitorView.vue';
import AdminHealthRulesView from './views/AdminHealthRulesView.vue';
import AdminModerationView from './views/AdminModerationView.vue';
import AdminEducationView from './views/AdminEducationView.vue';
import FaqAdmin from './views/FaqAdmin.vue';
import AdminProfileView from './views/AdminProfileView.vue';

const props = defineProps({
  reports: { type: Array, default: () => [] },
  lessons: { type: Array, default: () => [] },
  initialPage: { type: String, default: 'dashboard' },
});

const emit = defineEmits(['delete-report', 'update-lessons', 'moderation-updated', 'open-dashboard', 'exit']);

const MENU = [
  { key: 'dashboard', label: 'Dashboard', path: '/admin' },
  { key: 'aqi', label: 'Monitoring & Data AQI', path: '/admin/aqi' },
  { key: 'rekomendasi', label: 'Kelola Rekomendasi Kesehatan', path: '/admin/rekomendasi' },
  { key: 'komunitas', label: 'Moderasi Komunitas', path: '/admin/komunitas' },
  { key: 'laporan', label: 'Verifikasi Laporan Polusi', path: '/admin/laporan' },
  { key: 'faq', label: 'Kelola FAQ Komunitas', path: '/admin/faq' },
  { key: 'edukasi', label: 'PoluSee Belajar', path: '/admin/learning' },
  { key: 'profil', label: 'Profil Admin', path: '/admin/profil' },
];

function pageFromPath() {
  if (typeof window === 'undefined') return props.initialPage || 'dashboard';
  const path = window.location.pathname.toLowerCase().replace(/\/+$/, '');
  if (path.includes('/admin/faq')) return 'faq';
  if (path.includes('/admin/aqi') || path.includes('/admin/api')) return 'aqi';
  if (path.includes('/admin/rekomendasi')) return 'rekomendasi';
  if (path.includes('/admin/laporan')) return 'laporan';
  if (path.includes('/admin/komunitas') || path.includes('/admin/community') || path.includes('/admin/moderasi')) return 'komunitas';
  if (path.includes('/admin/edukasi') || path.includes('/admin/education') || path.includes('/admin/learning')) return 'edukasi';
  if (path.includes('/admin/profil') || path.includes('/admin/profile')) return 'profil';
  return 'dashboard';
}

const page = ref(pageFromPath());
const adminName = ref(userProfileStore.nama_lengkap || 'Admin PoluSee');
const toasts = ref([]);
const menuOpen = ref(false);
let toastCounter = 0;
const toastTimers = new Map();

function dismissToast(id) {
  const timer = toastTimers.get(id);
  if (timer) {
    clearTimeout(timer);
    toastTimers.delete(id);
  }
  toasts.value = toasts.value.filter((t) => t.id !== id);
}

function pushToast(payload) {
  if (!payload?.message) return;
  const id = `toast-${Date.now()}-${++toastCounter}`;
  toasts.value = [
    ...toasts.value.slice(-3),
    {
      id,
      type: payload.type || 'success',
      title: payload.title || '',
      message: payload.message,
    },
  ];
  const timer = setTimeout(() => dismissToast(id), 4500);
  toastTimers.set(id, timer);
}

const dashboard = ref(null);
const dashboardLoading = ref(false);
const dashboardError = ref('');

async function loadDashboard() {
  dashboardLoading.value = true;
  dashboardError.value = '';
  try {
    const res = await fetchAdminDashboard();
    dashboard.value = res?.data ?? res ?? null;
  } catch (err) {
    dashboardError.value = err?.message || 'Gagal memuat dashboard.';
  } finally {
    dashboardLoading.value = false;
  }
}

async function syncAdminIdentity() {
  try {
    const res = await fetchAdminProfil();
    const prof = res?.data?.profil ?? res?.profil ?? res?.data ?? res;
    if (prof?.nama_lengkap) {
      adminName.value = prof.nama_lengkap;
    }
  } catch {
    // Tetap gunakan nama dari authStore
  }
}

function navigate(target) {
  const item = MENU.find((m) => m.key === target) || MENU[0];
  page.value = item.key;
  menuOpen.value = false;
  window.scrollTo(0, 0);
  if (window.location.pathname !== item.path) {
    window.history.pushState(null, '', item.path);
  }
}

function goToMainDashboard() {
  menuOpen.value = false;
  emit('open-dashboard');
}

function handlePopState() {
  page.value = pageFromPath();
}

watch(page, (val) => {
  if (val === 'dashboard') loadDashboard();
});

onMounted(() => {
  window.addEventListener('popstate', handlePopState);
  loadDashboard();
  syncAdminIdentity();
});
onBeforeUnmount(() => {
  window.removeEventListener('popstate', handlePopState);
  for (const timer of toastTimers.values()) {
    clearTimeout(timer);
  }
  toastTimers.clear();
});

function handleNotify(payload) {
  pushToast(payload);
}
function handleEducationUpdated(list) {
  if (Array.isArray(list)) emit('update-lessons', list);
}
function handleModerationUpdated() {
  loadDashboard();
  emit('moderation-updated');
}
function handleProfileUpdated(profile) {
  if (profile?.nama_lengkap) adminName.value = profile.nama_lengkap;
  loadDashboard();
}

const pageTitle = computed(() => MENU.find((m) => m.key === page.value)?.label || 'Admin');
</script>

<template>
  <div class="adm-shell">
    <aside class="adm-sidebar" :class="{ open: menuOpen }">
      <div class="adm-brand">
        <div class="wordmark">Polu<span>See</span><span class="brand-dot" /></div>
        <small>ADMIN PANEL</small>
      </div>
      <nav aria-label="Menu pengelolaan">
        <p class="adm-nav-title">MENU PENGELOLAAN</p>
        <button
          v-for="item in MENU"
          :key="item.key"
          type="button"
          class="adm-nav-item"
          :class="{ active: page === item.key }"
          @click="navigate(item.key)"
        >
          {{ item.label }}
        </button>
      </nav>
      <div class="adm-sidebar-foot">
        <strong>{{ adminName }}</strong>
        <button
          type="button"
          class="adm-dashboard-btn"
          title="Kembali ke dashboard utama PoluSee"
          @click="goToMainDashboard"
        >
          <AppIcon name="home" :size="15" />
          <span>Kembali ke Dashboard</span>
        </button>
        <button type="button" class="adm-logout" @click="emit('exit')">Keluar admin</button>
      </div>
    </aside>

    <div class="adm-main">
      <header class="adm-topbar">
        <button type="button" class="adm-burger" aria-label="Buka menu" @click="menuOpen = !menuOpen">☰</button>
        <div class="adm-topbar-title">
          <small>POLUSEE · RUANG PANTAU UDARA &amp; KESEHATAN</small>
          <strong>{{ pageTitle }}</strong>
        </div>
        <div class="adm-topbar-actions">
          <button
            type="button"
            class="adm-topbar-home"
            title="Kembali ke dashboard utama PoluSee"
            @click="goToMainDashboard"
          >
            <AppIcon name="home" :size="15" />
            <span>Dashboard Utama</span>
          </button>
          <button type="button" class="adm-refresh" @click="loadDashboard">Segarkan</button>
        </div>
      </header>

      <main class="adm-content">
        <AdminToast :toasts="toasts" @dismiss="dismissToast" />

        <AdminDashboardView
          v-if="page === 'dashboard'"
          :dashboard="dashboard"
          :loading="dashboardLoading"
          :error="dashboardError"
          @navigate="navigate"
          @refresh="loadDashboard"
        />
        <AdminAqiMonitorView
          v-else-if="page === 'aqi'"
          @notify="handleNotify"
          @data-changed="loadDashboard"
        />
        <AdminHealthRulesView
          v-else-if="page === 'rekomendasi'"
          @notify="handleNotify"
          @rules-updated="loadDashboard"
        />
        <AdminModerationView
          v-else-if="page === 'komunitas' || page === 'laporan'"
          :active-section="page"
          @switch-section="navigate"
          @notify="handleNotify"
          @moderation-updated="handleModerationUpdated"
        />
        <AdminEducationView
          v-else-if="page === 'edukasi'"
          @notify="handleNotify"
          @education-updated="handleEducationUpdated"
        />
        <FaqAdmin v-else-if="page === 'faq'" @notify="handleNotify" />
        <AdminProfileView
          v-else-if="page === 'profil'"
          @notify="handleNotify"
          @profile-updated="handleProfileUpdated"
        />
      </main>
    </div>
  </div>
</template>

<style scoped>
.adm-shell { display: flex; min-height: 100vh; background: #f8f8f1; color: #263b3e; }
.adm-sidebar { width: 260px; flex-shrink: 0; background: #f1f1e6; border-right: 1px solid #d6dbd0; display: flex; flex-direction: column; position: sticky; top: 0; height: 100vh; }
.adm-brand { padding: 20px 20px 16px; border-bottom: 1px solid #d6dbd0; }
.adm-brand small { display: block; margin-top: 4px; font-size: 11px; letter-spacing: 0.08em; color: #54615b; }
.adm-sidebar nav { padding: 16px 12px; flex: 1; overflow-y: auto; }
.adm-nav-title { margin: 0 8px 10px; font-size: 11px; letter-spacing: 0.08em; color: #54615b; }
.adm-nav-item { display: block; width: 100%; text-align: left; padding: 11px 12px; margin-bottom: 2px; background: transparent; border: 0; border-left: 3px solid transparent; color: #263b3e; font: inherit; cursor: pointer; }
.adm-nav-item:hover { background: #e8eadf; }
.adm-nav-item.active { background: #fafaf5; border-left-color: #edce7e; font-weight: 600; }
.adm-sidebar-foot { padding: 16px 20px; border-top: 1px solid #d6dbd0; font-size: 13px; }
.adm-dashboard-btn { display: flex; align-items: center; justify-content: center; gap: 8px; width: 100%; margin-top: 10px; padding: 9px 12px; background: #fafaf5; border: 1px solid #aeb9ae; color: #285765; font: inherit; font-weight: 600; cursor: pointer; transition: background 0.15s, color 0.15s, border-color 0.15s; }
.adm-dashboard-btn:hover { background: #285765; border-color: #285765; color: #f8f8f1; }
.adm-logout { display: block; margin-top: 10px; background: none; border: 0; padding: 0; color: #285765; text-decoration: underline; cursor: pointer; font: inherit; }
.adm-main { flex: 1; min-width: 0; }
.adm-topbar { display: flex; align-items: center; gap: 16px; padding: 14px 28px; border-bottom: 1px solid #d6dbd0; background: #f8f8f1; }
.adm-topbar-title { flex: 1; min-width: 0; }
.adm-topbar small { display: block; font-size: 11px; letter-spacing: 0.06em; color: #54615b; }
.adm-topbar-actions { display: flex; align-items: center; gap: 12px; flex-shrink: 0; }
.adm-topbar-home { display: inline-flex; align-items: center; gap: 6px; padding: 7px 12px; background: #fafaf5; border: 1px solid #aeb9ae; color: #285765; font: inherit; font-size: 13px; font-weight: 600; cursor: pointer; transition: background 0.15s, color 0.15s, border-color 0.15s; }
.adm-topbar-home:hover { background: #285765; border-color: #285765; color: #f8f8f1; }
.adm-refresh { background: none; border: 0; color: #285765; cursor: pointer; font: inherit; }
.adm-burger { display: none; background: none; border: 1px solid #aeb9ae; padding: 4px 10px; font-size: 18px; cursor: pointer; }
.adm-content { padding: 24px 28px 48px; }
@media (max-width: 900px) {
  .adm-sidebar { position: fixed; z-index: 40; left: 0; transform: translateX(-100%); transition: transform 0.2s; }
  .adm-sidebar.open { transform: translateX(0); box-shadow: 6px 0 0 rgba(40, 87, 101, 0.25); }
  .adm-burger { display: inline-block; }
  .adm-topbar, .adm-content { padding-left: 16px; padding-right: 16px; }
  .adm-topbar-home span { display: none; }
}
</style>
