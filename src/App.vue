<script setup>
/**
 * ============================================================================
 * ROOT COMPONENT — POLUSEE WEB PLATFORM (VUE.JS + JAVASCRIPT ES6+)
 * File: src/App.vue
 * 100% Dinamis, Terhubung dengan Backend & IQAir AirVisual API
 * ============================================================================
 */
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue';
import AppIcon from './components/common/AppIcon.vue';
import CitySearchSelect from './components/common/CitySearchSelect.vue';
import AuthPage from './features/auth/AuthPage.vue';
import AqiRealtimeCard from './features/aqi/AqiRealtimeCard.vue';
import AirQualityDetail from './features/aqi/AirQualityDetail.vue';
import HistorySummaryCard from './features/history/HistorySummaryCard.vue';
import HistoryDetail from './features/history/HistoryDetail.vue';
import HomeMapCard from './features/map/HomeMapCard.vue';
import MapDetail from './features/map/MapDetail.vue';
import { CITY_COORDINATES, AVAILABLE_CITIES, findNearestSupportedCity, findNearestStation } from './features/map/stationsData';
import HomeHealthCard from './features/health/HomeHealthCard.vue';
import HealthRecommendations from './features/health/HealthRecommendations.vue';
import HomeEducationSection from './features/education/HomeEducationSection.vue';
import FaqSection from './features/faq/FaqSection.vue';
import ArticleQuickModal from './features/education/ArticleQuickModal.vue';
import EducationPage from './features/education/EducationPage.vue';
import { initialLessons } from './features/education/educationData';
import CommunityFeed from './features/community/CommunityFeed.vue';
import ReportDialog from './features/community/ReportDialog.vue';
import { initialReports, newReport } from './features/community/communityData';
import ProfileView from './features/profile/ProfileView.vue';
import AdminApp from './features/admin/AdminApp.vue';
import {
  getRealtimeAqiData,
  getCityStationsData,
  getHistoryAqiData,
  getHealthRecommendationData,
} from './services/aqiService';
import { apiRequest, togglePostLikeApi, saveStoredUser, getStoredToken, getStoredUser } from './services/apiClient';
import { logoutAccount, userProfileStore, updateProfileData } from './features/auth/authStore';

// ============================================================================
// SISTEM ROUTING URL & PERSISTENSI STATE (HTML5 HISTORY API)
// Setiap halaman memiliki Path/URL mandiri (/map, /community, /profile, dll.)
// dan TIDAK LAGI me-reset ke menu utama saat di-refresh (F5) atau auto-reload.
// ============================================================================
function isAuthenticated() {
  if (typeof window === 'undefined') return false;
  try {
    const token = getStoredToken();
    if (!token) return false;
    const stored = getStoredUser();
    return Boolean(stored && (stored.id_akun || stored.email));
  } catch {
    return false;
  }
}

function isAdminSession() {
  if (!isAuthenticated()) return false;
  const stored = getStoredUser();
  return String(userProfileStore.role || stored?.role || '').toUpperCase() === 'ADMIN';
}

function parseCurrentUrl() {
  if (typeof window === 'undefined') return { page: 'home', authPage: null, admin: false, target: null };
  const path = window.location.pathname.toLowerCase().replace(/\/$/, '') || '/';
  const loggedIn = isAuthenticated();

  if (path.startsWith('/admin')) {
    if (!loggedIn) {
      return { page: 'home', authPage: 'login', admin: false, target: 'admin' };
    }
    if (!isAdminSession()) {
      return { page: 'home', authPage: null, admin: false, target: null };
    }
    return { page: 'home', authPage: null, admin: true, target: null };
  }
  if (path === '/login') return { page: 'home', authPage: 'login', admin: false, target: null };
  if (path === '/register') return { page: 'home', authPage: 'register', admin: false, target: null };
  if (path === '/forgot-password' || path === '/forgot') return { page: 'home', authPage: 'forgot', admin: false, target: null };
  if (path === '/map' || path === '/peta') return { page: 'map-detail', authPage: null, admin: false, target: null };
  if (path === '/air-detail' || path === '/detail' || path === '/udara') return { page: 'air-detail', authPage: null, admin: false, target: null };
  if (path === '/history' || path === '/riwayat') return { page: 'history-detail', authPage: null, admin: false, target: null };
  if (path === '/health' || path === '/kesehatan') return { page: 'health-detail', authPage: null, admin: false, target: null };

  if (path === '/community' || path === '/komunitas') {
    if (!loggedIn) {
      return { page: 'home', authPage: 'login', admin: false, target: 'community' };
    }
    return { page: 'community', authPage: null, admin: false, target: null };
  }
  if (path === '/profile' || path === '/profil') {
    if (!loggedIn) {
      return { page: 'home', authPage: 'login', admin: false, target: 'profile' };
    }
    return { page: 'profile', authPage: null, admin: false, target: null };
  }
  if (path === '/education' || path === '/edukasi') return { page: 'education', authPage: null, admin: false, target: null };

  if (path === '/') {
    try {
      sessionStorage.removeItem('polusee_active_route');
    } catch {}
    return { page: 'home', authPage: null, admin: false, target: null };
  }

  return { page: 'home', authPage: null, admin: false, target: null };
}

const initialRoute = parseCurrentUrl();
const page = ref(initialRoute.page);
const admin = ref(initialRoute.admin);
const authPage = ref(initialRoute.authPage);
const redirectTarget = ref(initialRoute.target || null);

const isLoggedIn = computed(() => Boolean(userProfileStore.email || userProfileStore.id_akun));
const isAdminUser = computed(() => isLoggedIn.value && isAdminSession());

function navigateTo(targetPage) {
  if ((targetPage === 'profile' || targetPage === 'community') && !isLoggedIn.value) {
    redirectTarget.value = targetPage;
    authPage.value = 'login';
    return;
  }
  page.value = targetPage;
  window.scrollTo(0, 0);
}

function getRoutePath() {
  if (admin.value) {
    if (typeof window !== 'undefined' && window.location.pathname.startsWith('/admin')) {
      return window.location.pathname;
    }
    return '/admin';
  }
  if (authPage.value === 'login') return '/login';
  if (authPage.value === 'register') return '/register';
  if (authPage.value === 'forgot') return '/forgot-password';
  if (page.value === 'map-detail') return '/map';
  if (page.value === 'air-detail') return '/air-detail';
  if (page.value === 'history-detail') return '/history';
  if (page.value === 'health-detail') return '/health';
  if (page.value === 'community') return '/community';
  if (page.value === 'profile') return '/profile';
  if (page.value === 'education') return '/education';
  return '/';
}

let _suppressHistoryPush = false;

function syncUrlWithState(replace = false) {
  if (typeof window === 'undefined') return;
  const targetPath = getRoutePath();
  const currentPath = window.location.pathname;

  if (currentPath !== targetPath) {
    if (replace || _suppressHistoryPush) {
      window.history.replaceState({ page: page.value, authPage: authPage.value, admin: admin.value }, '', targetPath);
    } else {
      window.history.pushState({ page: page.value, authPage: authPage.value, admin: admin.value }, '', targetPath);
    }
  }

  try {
    sessionStorage.setItem('polusee_active_route', JSON.stringify({
      page: page.value,
      authPage: authPage.value,
      admin: admin.value,
    }));
  } catch {}
}

watch([page, admin, authPage], ([newPage, newAdmin, newAuthPage]) => {
  notification.value = false;
  if (newAdmin && !isAdminSession()) {
    admin.value = false;
    if (!isAuthenticated()) {
      redirectTarget.value = 'admin';
      authPage.value = 'login';
    } else {
      page.value = 'home';
    }
    return;
  }
  if (!newAuthPage && (newPage === 'profile' || newPage === 'community') && !isLoggedIn.value) {
    redirectTarget.value = newPage;
    authPage.value = 'login';
    return;
  }
  syncUrlWithState();
});

function handlePopState() {
  _suppressHistoryPush = true;
  const current = parseCurrentUrl();
  page.value = current.page;
  admin.value = current.admin;
  authPage.value = current.authPage;
  redirectTarget.value = current.target || null;

  if (typeof window !== 'undefined' && window.history) {
    const targetPath = getRoutePath();
    if (window.location.pathname !== targetPath) {
      window.history.replaceState(
        { page: page.value, authPage: authPage.value, admin: admin.value },
        '',
        targetPath
      );
    }
  }
  _suppressHistoryPush = false;
}
const savedCity = typeof localStorage !== 'undefined' ? (localStorage.getItem('polusee_selected_city') || userProfileStore.lokasi_default || 'Samarinda') : 'Samarinda';
const city = ref(savedCity);
const period = ref('24 jam');
const notification = ref(false);
const article = ref(null);
const point = ref(savedCity + ' Kota');
const zoom = ref(1);
const personalized = ref(false);
const report = ref(false);
const selectedReport = ref(null);
const createDraft = ref(newReport(city.value));

// Dynamic Backend / IQAir State
const realtimeData = ref(null);
const liveStations = ref([]);
const historyData = ref(null);
const healthData = ref(null);
const lessons = ref([...initialLessons]);

const REPORTS_CACHE_KEY = 'polusee_cached_reports';
const REPORTS_CACHE_TS_KEY = 'polusee_cached_reports_ts';
const CLIENT_FEED_TTL_MS = 5 * 60 * 1000; // 5 menit cache sisi client (hanya di-fetch saat buka Komunitas/Profil/Admin)
const LESSONS_CACHE_KEY = 'polusee_cached_lessons_v2';
const LESSONS_CACHE_TS_KEY = 'polusee_cached_lessons_ts_v2';
const CLIENT_LESSONS_TTL_MS = 30 * 60 * 1000; // 30 menit cache edukasi di browser

function getCachedReports() {
  try {
    const raw = localStorage.getItem(REPORTS_CACHE_KEY);
    return raw ? JSON.parse(raw) : [];
  } catch {
    return [];
  }
}

function isReportsCacheFresh() {
  try {
    const ts = Number(localStorage.getItem(REPORTS_CACHE_TS_KEY) || '0');
    return ts > 0 && Date.now() - ts < CLIENT_FEED_TTL_MS;
  } catch {
    return false;
  }
}

function saveCachedReports(items) {
  try {
    if (Array.isArray(items) && items.length > 0) {
      localStorage.setItem(REPORTS_CACHE_KEY, JSON.stringify(items));
      localStorage.setItem(REPORTS_CACHE_TS_KEY, String(Date.now()));
    }
  } catch {}
}

const initialCachedReports = getCachedReports();
const reports = ref(initialCachedReports);
const loadingData = ref(true);
const loadingFeed = ref(initialCachedReports.length === 0);

// Live Device Location Tracking State
const userDeviceLocation = ref(null); // { lat, lon, accuracy }
const isLiveTracking = ref(true); // Default true: Lokasi default adalah posisi map device dijalankan
let geolocationWatchId = null;

// Stasiun terdekat aktif (sinkron antara lokasi GPS, kartu peta, dan kartu AQI utama)
const activeNearestStation = computed(() => {
  if (!liveStations.value || liveStations.value.length === 0) return null;
  // 1. Jika point sudah dipilih atau dicocokkan (misal: 'Bandung Selatan')
  if (point.value) {
    const found = liveStations.value.find((s) => s.name === point.value);
    if (found) return found;
  }
  // 2. Jika GPS user aktif, cari stasiun terdekat geografis
  if (userDeviceLocation.value?.lat != null && userDeviceLocation.value?.lon != null) {
    const nearest = findNearestStation(userDeviceLocation.value.lat, userDeviceLocation.value.lon, liveStations.value);
    if (nearest) return nearest;
  }
  return liveStations.value[0];
});

const aqi = computed(() => {
  if (activeNearestStation.value && activeNearestStation.value.aqi != null) {
    return activeNearestStation.value.aqi;
  }
  return realtimeData.value?.aqi ?? null;
});

const pm25 = computed(() => {
  if (activeNearestStation.value && activeNearestStation.value.pm25 != null) {
    return activeNearestStation.value.pm25;
  }
  return realtimeData.value?.pm25 ?? null;
});
const updatedAt = computed(() => realtimeData.value?.updatedAt ?? '--.--');
const showAlertDot = computed(
  () =>
    aqi.value != null &&
    aqi.value > 100 &&
    (!isLoggedIn.value || userProfileStore.peringatan_aqi_100 !== false)
);
const cityProvince = computed(
  () => realtimeData.value?.province || CITY_COORDINATES[city.value]?.province || 'Indonesia'
);

const activeReport = computed(() => {
  if (!selectedReport.value) return null;
  const targetId =
    typeof selectedReport.value === 'object' ? selectedReport.value.id : selectedReport.value;
  return (
    reports.value.find((item) => item.id === targetId) ||
    (typeof selectedReport.value === 'object' ? selectedReport.value : null)
  );
});


const groupedCities = computed(() => {
  const groups = {};
  AVAILABLE_CITIES.forEach((c) => {
    const reg = c.region || 'Lainnya';
    if (!groups[reg]) groups[reg] = [];
    groups[reg].push(c);
  });
  return groups;
});

// Mengambil seluruh data kota dari Backend Express (terintegrasi IQAir)
async function fetchCityData(cityName = city.value, lat = null, lon = null) {
  loadingData.value = true;
  try {
    const targetLat = (lat != null)
      ? lat
      : (isLiveTracking.value && userDeviceLocation.value?.lat != null ? userDeviceLocation.value.lat : null);
    const targetLon = (lon != null)
      ? lon
      : (isLiveTracking.value && userDeviceLocation.value?.lon != null ? userDeviceLocation.value.lon : null);

    const [aqiRes, stationsRes, historyRes] = await Promise.allSettled([
      getRealtimeAqiData(cityName, targetLat, targetLon),
      getCityStationsData(cityName),
      getHistoryAqiData(cityName, period.value),
    ]);

    if (aqiRes.status === 'fulfilled' && aqiRes.value) {
      realtimeData.value = aqiRes.value;
    }

    if (stationsRes.status === 'fulfilled' && stationsRes.value) {
      liveStations.value = stationsRes.value;
      if (liveStations.value.length > 0) {
        if (targetLat != null && targetLon != null) {
          const nearestSt = findNearestStation(targetLat, targetLon, liveStations.value);
          if (nearestSt) {
            point.value = nearestSt.name;
          } else {
            point.value = liveStations.value[0].name;
          }
        } else if (!point.value || !point.value.includes(cityName)) {
          point.value = liveStations.value[0].name;
        }
      }
    }

    if (historyRes.status === 'fulfilled' && historyRes.value) {
      historyData.value = historyRes.value;
    }

    // Rekomendasi kesehatan dinamis dari backend rule-engine
    const curAqi = realtimeData.value?.aqi ?? 100;
    const recRes = await getHealthRecommendationData(
      curAqi,
      userProfileStore.kategori_rentan || 'Umum'
    );
    if (recRes) {
      healthData.value = recRes;
    }
  } catch (err) {
    console.warn('[PoluSee Frontend] Gagal mengambil live data:', err.message);
  } finally {
    loadingData.value = false;
  }
}

// Guard anti double-fetch ketika GPS mengupdate city lalu langsung memanggil fetchCityData
let skipNextCityWatch = false;

// Inisialisasi Live Tracking lokasi perangkat (posisi default map saat dijalankan)
async function initLiveLocationTracking() {
  if (typeof navigator === 'undefined' || !navigator.geolocation) {
    console.info('[PoluSee Live GPS] Geolocation API tidak didukung browser.');
    isLiveTracking.value = false;
    await fetchCityData(city.value);
    return;
  }

  isLiveTracking.value = true;
  loadingData.value = true;

  navigator.geolocation.getCurrentPosition(
    async (position) => {
      try {
        const lat = Number(position.coords.latitude.toFixed(6));
        const lon = Number(position.coords.longitude.toFixed(6));
        const accuracy = position.coords.accuracy;

        userDeviceLocation.value = { lat, lon, accuracy };
        console.log(`[PoluSee Live GPS] Posisi perangkat terdeteksi: ${lat}, ${lon} (akurasi ${accuracy}m)`);

        const nearest = findNearestSupportedCity(lat, lon);
        if (nearest) {
          const nearestSt = findNearestStation(lat, lon, CITY_COORDINATES[nearest]?.stations);
          if (nearestSt) {
            point.value = nearestSt.name;
          } else {
            point.value = nearest + ' Kota';
          }
          try { localStorage.setItem('polusee_selected_city', nearest); } catch {}
        }

        await fetchCityData(city.value, lat, lon);
        startWatchingLocation();
      } catch (err) {
        console.warn('[PoluSee Live GPS] Gagal memproses lokasi perangkat:', err);
        await fetchCityData(city.value);
      } finally {
        loadingData.value = false;
      }
    },
    async (err) => {
      console.warn('[PoluSee Live GPS] Akses lokasi tidak diizinkan atau timeout:', err.message);
      isLiveTracking.value = false;
      loadingData.value = false;
      await fetchCityData(city.value);
    },
    {
      enableHighAccuracy: true,
      timeout: 8000,
      maximumAge: 10000,
    }
  );
}

function startWatchingLocation() {
  if (geolocationWatchId != null || typeof navigator === 'undefined' || !navigator.geolocation) return;

  geolocationWatchId = navigator.geolocation.watchPosition(
    (pos) => {
      const lat = Number(pos.coords.latitude.toFixed(6));
      const lon = Number(pos.coords.longitude.toFixed(6));
      const accuracy = pos.coords.accuracy;

      userDeviceLocation.value = { lat, lon, accuracy };

      if (isLiveTracking.value) {
        const nearest = findNearestSupportedCity(lat, lon);
        if (nearest && nearest !== city.value) {
          city.value = nearest;
        }
        const nearestSt = findNearestStation(lat, lon, liveStations.value.length > 0 ? liveStations.value : CITY_COORDINATES[city.value]?.stations);
        if (nearestSt && point.value !== nearestSt.name) {
          point.value = nearestSt.name;
        }
      }
    },
    (err) => {
      console.warn('[PoluSee Live GPS Watch]:', err.message);
    },
    {
      enableHighAccuracy: true,
      maximumAge: 15000,
    }
  );
}

async function toggleLiveLocationTracking() {
  if (isLiveTracking.value) {
    isLiveTracking.value = false;
  } else {
    isLiveTracking.value = true;
    if (userDeviceLocation.value && userDeviceLocation.value.lat != null) {
      const nearest = findNearestSupportedCity(
        userDeviceLocation.value.lat,
        userDeviceLocation.value.lon
      );
      if (nearest) city.value = nearest;
      await fetchCityData(city.value, userDeviceLocation.value.lat, userDeviceLocation.value.lon);
    } else {
      await initLiveLocationTracking();
    }
  }
}

function onManualCityChange() {
  isLiveTracking.value = false;
}

let hasFetchedFeedInSession = false;
let hasFetchedLessonsInSession = false;
let hasFetchedProfileInSession = false;

function getCachedLessons() {
  try {
    const ts = Number(localStorage.getItem(LESSONS_CACHE_TS_KEY) || '0');
    if (ts > 0 && Date.now() - ts < CLIENT_LESSONS_TTL_MS) {
      const raw = localStorage.getItem(LESSONS_CACHE_KEY);
      const parsed = raw ? JSON.parse(raw) : null;
      if (Array.isArray(parsed) && parsed.length > 0) return parsed;
    }
  } catch {}
  return null;
}

function saveCachedLessons(items) {
  try {
    if (Array.isArray(items) && items.length > 0) {
      localStorage.setItem(LESSONS_CACHE_KEY, JSON.stringify(items));
      localStorage.setItem(LESSONS_CACHE_TS_KEY, String(Date.now()));
    }
  } catch {}
}

async function fetchCommunityFeed(force = false) {
  if (!force && (hasFetchedFeedInSession || (reports.value.length > 0 && isReportsCacheFresh()))) {
    loadingFeed.value = false;
    return;
  }
  loadingFeed.value = reports.value.length === 0;
  try {
    const feedRes = await apiRequest('/komunitas/feed');
    const feedItems = feedRes?.reports || feedRes?.feed_komunitas;
    if (Array.isArray(feedItems)) {
      reports.value = feedItems.map((r) => {
        const img =
          r.image ||
          r.photo ||
          r.url_foto_bukti ||
          'https://images.unsplash.com/photo-1555066657-4ea53882eaba?auto=format&fit=crop&w=1200&q=85';
        return {
          ...r,
          image: img,
          photo: img,
          avatar: r.avatar || r.foto_profil || '',
        };
      });
      saveCachedReports(reports.value);
      hasFetchedFeedInSession = true;
    }
  } catch (err) {
    console.warn('[PoluSee Frontend] Gagal memuat feed komunitas:', err.message);
  } finally {
    loadingFeed.value = false;
  }
}

async function fetchEducationData(force = false) {
  if (!force && hasFetchedLessonsInSession) return;
  if (!force) {
    const cached = getCachedLessons();
    if (cached) {
      lessons.value = cached;
      hasFetchedLessonsInSession = true;
      return;
    }
  }
  try {
    const eduRes = await apiRequest('/edukasi');
    if (eduRes?.list_konten?.length > 0) {
      const cleanStr = (s) => (s ? String(s).replace(/\\r\\n/g, '\n').replace(/\\n/g, '\n').replace(/\r\n/g, '\n') : '');
      lessons.value = eduRes.list_konten.map((item, idx) => {
        const titleCandidate = cleanStr(item.judul_konten || item.title || '');
        const fallback =
          initialLessons.find((f) => f.title === titleCandidate) || {};
        const title = titleCandidate || fallback.title || 'Materi Edukasi Udara';
        const topic = cleanStr(item.kategori_topik || item.topic || fallback.topic || 'Kenali udara');
        const rawMateri = cleanStr(item.isi_materi || '');

        let sections = [];
        if (Array.isArray(item.sections) && item.sections.length > 0) {
          sections = item.sections.map((s) => cleanStr(s).trim()).filter(Boolean);
        } else if (rawMateri) {
          sections = rawMateri.split(/\n+/).map((p) => p.trim()).filter(Boolean);
        } else {
          sections = fallback.sections ? fallback.sections.map((s) => cleanStr(s)) : [];
        }
        const rawRingkasan = cleanStr(item.ringkasan || item.summary || '').trim();
        const summary =
          (rawRingkasan ? rawRingkasan.replace(/\n+/g, ' ') : '') ||
          sections[0] ||
          cleanStr(fallback.summary || '');

        const cover = item.media_url || item.cover || fallback.cover || '';
        const minutes = item.estimasi_menit || item.minutes || fallback.minutes || 4;
        const audience = cleanStr(item.target_pembaca || item.audience || fallback.audience || 'Semua orang');

        return {
          ...fallback,
          ...item,
          id: item.id_konten || item.id || `edu-${idx}`,
          title,
          topic,
          summary,
          sections,
          cover,
          minutes,
          audience,
        };
      });
      saveCachedLessons(lessons.value);
      hasFetchedLessonsInSession = true;
    }
  } catch (err) {
    console.warn('[PoluSee Frontend] Gagal memuat edukasi:', err.message);
  }
}

async function fetchUserProfileData(force = false) {
  if (!getStoredToken()) return;
  if (!force && (hasFetchedProfileInSession || userProfileStore.id_akun)) return;
  try {
    const profRes = await apiRequest('/profile');
    if (profRes?.profil_user) {
      Object.assign(userProfileStore, profRes.profil_user);
      saveStoredUser(userProfileStore);
      hasFetchedProfileInSession = true;
    }
  } catch (err) {
    console.warn('[PoluSee Frontend] Gagal memuat profil:', err.message);
  }
}

// Fetch hanya data yang BENAR-BENAR dibutuhkan oleh halaman yang sedang dibuka (on-demand)
async function fetchGlobalData(forceFeed = false) {
  try {
    const isFeedPage = page.value === 'community' || page.value === 'profile' || admin.value;
    const isEduPage = page.value === 'home' || page.value === 'education' || admin.value;
    const needsProfile = page.value === 'profile' || (Boolean(getStoredToken()) && !userProfileStore.id_akun);

    await Promise.allSettled([
      isEduPage ? fetchEducationData(false) : Promise.resolve(null),
      needsProfile ? fetchUserProfileData(false) : Promise.resolve(null),
      isFeedPage || forceFeed ? fetchCommunityFeed(forceFeed) : Promise.resolve(null),
    ]);
  } catch (err) {
    console.warn('[PoluSee Frontend] Gagal mengambil data global:', err.message);
  } finally {
    loadingFeed.value = false;
  }
}

// Fetch otomatis hanya saat user membuka halaman terkait (tidak menembak Supabase saat reload halaman lain)
watch(page, (newPage) => {
  if (newPage === 'community' || newPage === 'profile') {
    fetchCommunityFeed(false);
  }
  if (newPage === 'profile') {
    fetchUserProfileData(false);
  }
  if (newPage === 'home' || newPage === 'education') {
    fetchEducationData(false);
  }
});

watch(admin, (isAdmin) => {
  if (isAdmin) {
    fetchCommunityFeed(false);
    fetchEducationData(false);
  }
});

// Ketika kota berubah, panggil kembali API backend (hindari double-fetch saat GPS init)
watch(city, async (newCity) => {
  if (skipNextCityWatch) {
    skipNextCityWatch = false;
    return;
  }
  await fetchCityData(newCity);
});

// Ketika periode riwayat berubah, ambil time-series baru (1x request saja)
watch(period, async (newPeriod) => {
  try {
    const h = await getHistoryAqiData(city.value, newPeriod);
    if (h) historyData.value = h;
  } catch {
    // Selesai
  }
});

async function handleHistoryPeriodChange(newP) {
  if (period.value === newP) return;
  // Cukup ubah period.value; watch(period) di atas akan mengeksekusi fetch 1x (tanpa double-fetch)
  period.value = newP;
}

function saveReport(updated) {
  reports.value = reports.value.map((item) =>
    item.id === updated.id ? { ...item, ...updated } : item
  );
  if (
    selectedReport.value &&
    typeof selectedReport.value === 'object' &&
    selectedReport.value.id === updated.id
  ) {
    selectedReport.value = { ...selectedReport.value, ...updated };
  }
  saveCachedReports(reports.value);
}

async function handleToggleLike(updated) {
  const prev = reports.value.find((item) => item.id === updated.id);
  saveReport(updated);
  try {
    const res = await togglePostLikeApi(updated.id_post || updated.id);
    if (res && res.success) {
      saveReport({
        ...updated,
        liked: res.liked,
        likes: res.likes,
      });
    }
  } catch (err) {
    if (prev) {
      saveReport(prev);
    }
    console.warn('Gagal sinkron like ke Supabase:', err);
  }
}

function handleCreateReportSaved(created) {
  const img =
    created.image ||
    created.photo ||
    'https://images.unsplash.com/photo-1555066657-4ea53882eaba?auto=format&fit=crop&w=1200&q=85';
  const norm = {
    ...created,
    id_user: created.id_user || userProfileStore.id_akun,
    userId: created.userId || created.id_user || userProfileStore.id_akun,
    author: created.author || userProfileStore.nama_lengkap || 'Pengguna PoluSee',
    user: created.user || userProfileStore.username || '@pengguna',
    email: created.email || userProfileStore.email || '',
    image: img,
    photo: img,
    avatar:
      created.avatar ||
      userProfileStore.foto_profil ||
      '',
  };
  reports.value = [norm, ...reports.value];
  saveCachedReports(reports.value);
}

function handleDeleteActiveReport() {
  if (!activeReport.value) return;
  const targetId = activeReport.value.id;
  reports.value = reports.value.filter((item) => item.id !== targetId);
  saveCachedReports(reports.value);
  selectedReport.value = null;
}

function handleAdminLessonsUpdated(updatedList) {
  if (Array.isArray(updatedList)) {
    lessons.value = updatedList;
    saveCachedLessons(updatedList);
    hasFetchedLessonsInSession = true;
  } else {
    hasFetchedLessonsInSession = false;
    try {
      localStorage.removeItem(LESSONS_CACHE_KEY);
      localStorage.removeItem(LESSONS_CACHE_TS_KEY);
    } catch {}
  }
}

function handleAdminModerationUpdated() {
  hasFetchedFeedInSession = false;
  try {
    localStorage.removeItem(REPORTS_CACHE_KEY);
    localStorage.removeItem(REPORTS_CACHE_TS_KEY);
  } catch {}
  fetchCommunityFeed(true);
}

function handleDeleteReportById(id) {
  reports.value = reports.value.filter((item) => item.id !== id);
  saveCachedReports(reports.value);
}

async function handleLoginSuccess(payload = {}) {
  authPage.value = null;
  if (payload.role === 'ADMIN' || (redirectTarget.value === 'admin' && isAdminSession())) {
    redirectTarget.value = null;
    admin.value = true;
    return;
  }
  await fetchGlobalData(true);
  const curAqi = aqi.value ?? realtimeData.value?.aqi ?? 100;
  getHealthRecommendationData(curAqi, userProfileStore.kategori_rentan || 'Umum')
    .then((rec) => {
      if (rec) healthData.value = rec;
    })
    .catch(() => {});

  const dest = payload.target || redirectTarget.value;
  redirectTarget.value = null;
  if (dest && dest !== 'admin') {
    page.value = dest;
  } else {
    page.value = 'home';
  }
  window.scrollTo(0, 0);
}

function openLogin() {
  redirectTarget.value = null;
  authPage.value = 'login';
}

async function handleSavePreferences() {
  personalized.value = true;
  const curAqi = aqi.value ?? realtimeData.value?.aqi ?? 100;
  try {
    const recRes = await getHealthRecommendationData(
      curAqi,
      userProfileStore.kategori_rentan || 'Umum'
    );
    if (recRes) {
      healthData.value = recRes;
    }
  } catch {
    // Abaikan error sementara
  }
}

function handleOpenAirDetailFromMap(selectedCity) {
  if (typeof selectedCity === 'string' && selectedCity.trim() && selectedCity !== city.value) {
    isLiveTracking.value = false;
    city.value = selectedCity;
  }
  page.value = 'air-detail';
  window.scrollTo(0, 0);
}

function handleAuthCancel() {
  authPage.value = null;
  redirectTarget.value = null;
  page.value = 'home';
  window.scrollTo(0, 0);
}

function handleLogout() {
  logoutAccount();
  hasFetchedProfileInSession = false;
  hasFetchedFeedInSession = false;
  hasFetchedLessonsInSession = false;
  notification.value = false;
  article.value = null;
  report.value = false;
  selectedReport.value = null;
  redirectTarget.value = null;

  try {
    sessionStorage.removeItem('polusee_active_route');
    localStorage.removeItem(REPORTS_CACHE_KEY);
    localStorage.removeItem(REPORTS_CACHE_TS_KEY);
    localStorage.removeItem(LESSONS_CACHE_KEY);
    localStorage.removeItem(LESSONS_CACHE_TS_KEY);
  } catch {}

  _suppressHistoryPush = true;
  admin.value = false;
  page.value = 'home';
  authPage.value = 'login';
  _suppressHistoryPush = false;

  if (typeof window !== 'undefined' && window.history) {
    const loginState = { page: 'home', authPage: 'login', admin: false };
    window.history.replaceState(loginState, '', '/login');
  }
}

function goHome() {
  navigateTo('home');
}

function handleOpenUserDashboard() {
  admin.value = false;
  authPage.value = null;
  page.value = 'home';
  window.scrollTo(0, 0);
}

function openAdminPanel() {
  if (!isAdminSession()) return;
  authPage.value = null;
  redirectTarget.value = null;
  admin.value = true;
  window.scrollTo(0, 0);
}

const navItems = [
  { id: 'community', icon: 'book', label: 'Komunitas' },
  { id: 'home', icon: 'home', label: 'Beranda' },
  { id: 'profile', icon: 'user', label: 'Profil' },
];

onMounted(async () => {
  syncUrlWithState(true);
  window.addEventListener('popstate', handlePopState);
  await fetchGlobalData();
  await initLiveLocationTracking();
});

onBeforeUnmount(() => {
  window.removeEventListener('popstate', handlePopState);
  if (geolocationWatchId != null && typeof navigator !== 'undefined' && navigator.geolocation) {
    navigator.geolocation.clearWatch(geolocationWatchId);
    geolocationWatchId = null;
  }
});
</script>

<template>
  <AdminApp
    v-if="admin"
    :reports="reports"
    :lessons="lessons"
    @update-lessons="handleAdminLessonsUpdated"
    @moderation-updated="handleAdminModerationUpdated"
    @delete-report="handleDeleteReportById"
    @open-dashboard="handleOpenUserDashboard"
    @exit="handleLogout"
  />
  <AuthPage
    v-else-if="authPage"
    :mode="authPage"
    @admin="
      authPage = null;
      admin = true;
    "
    @navigate="authPage = $event"
    @cancel="handleAuthCancel"
    @login="handleLoginSuccess"
  />
  <div v-else class="app-shell">
    <aside class="sidebar">
      <button
        type="button"
        class="brand-mark relative"
        aria-label="PoluSee beranda"
        @click="goHome"
      >
        <AppIcon name="wind" :size="29" />
        <span
          class="absolute -right-1 -bottom-1 flex h-4 w-4 items-center justify-center bg-[#edce7e] text-[length:var(--text-caption)] font-extrabold text-[#285765]"
        >
          P
        </span>
      </button>
      <nav>
        <button
          v-for="item in navItems"
          :key="item.id"
          :class="`nav-item ${page === item.id ? 'active' : ''}`"
          :aria-label="item.label"
          :title="item.label"
          @click="navigateTo(item.id)"
        >
          <AppIcon :name="item.icon" />
          <span>{{ item.label }}</span>
        </button>
      </nav>
      <div class="sidebar-bottom" />
    </aside>

    <div class="workspace">
      <header class="topbar">
        <button type="button" class="wordmark" @click="goHome">
          Polu<span>See</span><span class="brand-dot" />
        </button>
        <span class="header-tag">Pantau kualitas udara harian di sekitarmu</span>
        <div class="top-actions">
          <div class="notification-wrap">
            <button
              type="button"
              class="icon-button bell"
              aria-label="Notifikasi kualitas udara"
              @click="notification = !notification"
            >
              <AppIcon name="bell" /><i v-if="showAlertDot" />
            </button>
            <div v-if="notification" class="notification-panel">
              <strong>Peringatan kualitas udara</strong>
              <p>
                AQI {{ city }} saat ini {{ aqi ?? '--' }} ({{ realtimeData?.category || 'Memuat' }}).
                {{
                  aqi != null && aqi > 100
                    ? 'Kurangi aktivitas luar ruangan, gunakan masker N95.'
                    : 'Kualitas udara relatif baik. Nikmati aktivitas luar dengan bijak.'
                }}
              </p>
              <small>Diperbarui pukul {{ updatedAt }}</small>
            </div>
          </div>
          <div class="flex items-center gap-2.5 pl-3 border-l border-[#aeb9ae]/70">
            <div v-if="userProfileStore.email" class="hidden sm:flex items-center gap-2">
              <div class="h-8 w-8 rounded-full overflow-hidden border border-[#aeb9ae] bg-[#285765] text-[#edce7e] flex items-center justify-center text-xs font-bold shrink-0">
                <img v-if="userProfileStore.foto_profil" :src="userProfileStore.foto_profil" width="32" height="32" class="h-full w-full object-cover" :alt="userProfileStore.nama_lengkap || 'Avatar'" />
                <span v-else>{{ (userProfileStore.nama_lengkap || userProfileStore.email || 'P').slice(0, 1).toUpperCase() }}</span>
              </div>
              <div class="flex flex-col text-right">
                <span class="text-xs font-semibold text-[#263b3e] leading-tight">{{ userProfileStore.nama_lengkap || userProfileStore.email }}</span>
                <span class="text-[11px] text-[#54615b] leading-tight">{{ userProfileStore.email }} · <span class="bg-[#edce7e] px-1.5 py-0.5 text-[10px] font-bold text-[#263b3e]">{{ userProfileStore.role || 'USER' }}</span></span>
              </div>
            </div>
            <div v-else class="hidden sm:flex flex-col text-right">
              <span class="text-xs font-semibold text-[#263b3e] leading-tight">Pengunjung</span>
              <span class="text-[11px] text-[#54615b] leading-tight">Belum masuk</span>
            </div>
            <button
              v-if="isAdminUser"
              class="flex items-center gap-1.5 px-3 min-h-[40px] border border-[#285765] bg-[#edce7e] text-[#263b3e] text-xs font-semibold hover:bg-[#285765] hover:text-[#f8f8f1] transition"
              type="button"
              aria-label="Buka Panel Admin"
              title="Kembali ke Panel Admin"
              @click="openAdminPanel"
            >
              <AppIcon name="shield" :size="14" />
              <span>Panel Admin</span>
            </button>
            <button
              class="flex items-center gap-1.5 px-3 min-h-[40px] border border-[#aeb9ae] bg-[#fafaf5] text-[#285765] text-xs font-semibold hover:border-[#285765] hover:bg-[#285765] hover:text-[#f8f8f1] transition"
              type="button"
              :aria-label="isLoggedIn ? 'Ganti Akun atau Keluar' : 'Masuk ke Akun'"
              :title="isLoggedIn ? 'Ganti Akun / Logout' : 'Masuk / Login'"
              @click="isLoggedIn ? handleLogout() : openLogin()"
            >
              <svg
                width="14"
                height="14"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <path d="M10 17l5-5-5-5M15 12H3M14 4h5a2 2 0 0 1 2 2v12a2 2 0 0 1-2 2h-5" />
              </svg>
              <span>{{ isLoggedIn ? 'Keluar' : 'Masuk' }}</span>
            </button>
          </div>
        </div>
      </header>

      <main>
        <EducationPage
          v-if="page === 'education'"
          :lessons="lessons"
          @back="goHome"
          @require-login="openLogin"
        />
        <HistoryDetail
          v-else-if="page === 'history-detail'"
          :city="city"
          :aqi="aqi"
          :initial-period="period"
          :history-data="historyData"
          @change-period="handleHistoryPeriodChange"
          @back="goHome"
        />
        <MapDetail
          v-else-if="page === 'map-detail'"
          :city="city"
          :aqi="aqi"
          :initial-point="point"
          :live-stations="liveStations"
          :user-location="userDeviceLocation"
          :is-live-tracking="isLiveTracking"
          :history-data="historyData"
          :realtime-data="realtimeData"
          :loading="loadingData || aqi == null || !liveStations?.length"
          @back="goHome"
          @detail="handleOpenAirDetailFromMap"
        />
        <HealthRecommendations
          v-else-if="page === 'health-detail'"
          :city="city"
          :aqi="aqi"
          :health-data="healthData"
          :loading="loadingData || !healthData || aqi == null"
          @back="goHome"
          @profile="navigateTo('profile')"
        />
        <AirQualityDetail
          v-else-if="page === 'air-detail'"
          :city="city"
          :aqi="aqi"
          :realtime-data="realtimeData"
          @back="goHome"
        />
        <template v-else>
          <div class="page-heading">
            <div>
              <div class="eyebrow">
                RUANG PANTAU UDARA /
                {{ page === 'home' ? 'DASHBOARD' : page === 'profile' ? 'PROFIL' : 'KOMUNITAS' }}
              </div>
              <h1>
                <template v-if="page === 'home'">
                  Kenali udara.<br class="mobile-break" /> Lindungi diri.
                </template>
                <template v-else-if="page === 'profile'">
                  Kesehatan dimulai dari diri.
                </template>
                <template v-else>
                  Udara kita. Cerita kita.
                </template>
              </h1>
              <p>
                {{
                  page === 'home'
                    ? 'Pantau udara real-time di sekitarmu, ambil langkah yang lebih baik hari ini.'
                    : page === 'profile'
                      ? 'Sesuaikan rekomendasi dengan kebutuhan kesehatanmu.'
                      : 'Bersama, kita bisa membuat udara menjadi lebih baik.'
                }}
              </p>
            </div>
            <div v-if="page !== 'profile'" class="location-group">
              <button
                type="button"
                :class="['live-track-btn', isLiveTracking ? 'active' : '']"
                :title="isLiveTracking ? 'Live GPS aktif: Posisi peta & AQI mengikuti perangkat Anda' : 'Klik untuk mengaktifkan live tracking posisi perangkat Anda'"
                @click="toggleLiveLocationTracking"
              >
                <span class="live-dot-wrap">
                  <span v-if="isLiveTracking" class="live-dot-ping"></span>
                  <span class="live-dot-core"></span>
                </span>
                <span>{{ isLiveTracking ? ' Live GPS' : 'Posisi Saya' }}</span>
              </button>

              <CitySearchSelect
                v-model="city"
                :cities="AVAILABLE_CITIES"
                :province="cityProvince"
                :collapsible="page === 'home'"
                @change="onManualCityChange"
              />
            </div>
          </div>


          <template v-if="page === 'home'">
            <div class="overview-grid">
              <AqiRealtimeCard
                :city="city"
                :station-name="activeNearestStation?.name || point || city"
                :aqi="aqi"
                :pm25="pm25"
                :pm10="activeNearestStation?.pm10 ?? realtimeData?.pm10"
                :updated-at="updatedAt"
                :weather="realtimeData?.weather"
                :realtime-data="realtimeData"
                :source="realtimeData?.source"
                @open-detail="page = 'air-detail'"
              />
              <HistorySummaryCard
                :period="period"
                :history-data="historyData"
                :loading="loadingData || !historyData || !historyData?.series?.length"
                @update:period="period = $event"
                @open-history="page = 'history-detail'"
              />
            </div>

            <div class="detail-grid">
              <HomeMapCard
                :city="city"
                :aqi="aqi"
                :point="point"
                :zoom="zoom"
                :live-stations="liveStations"
                :user-location="userDeviceLocation"
                :is-live-tracking="isLiveTracking"
                :loading="loadingData || aqi == null || !liveStations?.length"
                @update:point="point = $event"
                @update:zoom="zoom = $event"
                @open-map-detail="navigateTo('map-detail')"
              />
              <HomeHealthCard
                :city="city"
                :aqi="aqi"
                :health-data="healthData"
                :loading="loadingData || !healthData || aqi == null"
                @open-health="navigateTo('health-detail')"
                @open-profile="navigateTo('profile')"
              />
            </div>

            <HomeEducationSection
              :lessons="lessons"
              @open-education="navigateTo('education')"
              @select-article="article = $event"
            />
            <FaqSection />
          </template>

          <ProfileView
            v-else-if="page === 'profile'"
            :reports="reports"
            :personalized="personalized"
            @select-report="selectedReport = $event"
            @save-preferences="handleSavePreferences"
          />

          <CommunityFeed
            v-else
            :reports="reports"
            :city="city"
            :loading="loadingFeed"
            @create-report="
              createDraft = newReport(city);
              report = true;
            "
            @select-report="selectedReport = $event"
            @toggle-like="handleToggleLike"
          />
        </template>

        <footer>
          <small>Data kualitas udara diperbarui berkala dari stasiun pemantau kota.</small>
        </footer>
      </main>
    </div>

    <ArticleQuickModal
      :article-index="article"
      :lessons="lessons"
      @close="article = null"
      @next="article = $event"
      @open-education="
        article = null;
        navigateTo('education');
      "
    />

    <ReportDialog
      v-if="activeReport"
      :key="activeReport.id"
      :report="activeReport"
      @save="saveReport"
      @delete="handleDeleteActiveReport"
      @close="selectedReport = null"
    />

    <ReportDialog
      v-if="report"
      :key="createDraft.id"
      creating
      :report="createDraft"
      @save="handleCreateReportSaved"
      @delete="() => {}"
      @close="report = false"
    />
  </div>
</template>
