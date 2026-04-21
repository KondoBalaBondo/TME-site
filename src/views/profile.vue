<template>
  <section class="wrap">
    <!-- FEJLÉC -->
    <header class="top">
      <div class="title">
        <h1>Profil</h1>
        <p class="sub" v-if="profile">
          Bejelentkezve: <b>{{ profile.username }}</b>
          <span v-if="isAdmin" class="badge">ADMIN</span>
          <span v-else class="badge badge-user">USER</span>
          <span v-if="devOffline" class="badge badge-dev">OFFLINE DEV</span>
        </p>
      </div>

      <button class="btn ghost" @click="logout">Kijelentkezés</button>
    </header>

    <div v-if="errorMsg" class="errorbox">
      {{ errorMsg }}
    </div>

    <div v-if="loading" class="loading">Betöltés...</div>

    <div v-else-if="profile" class="grid">
      <!-- PÉNZ -->
      <div class="card money">
        <div class="card-head">
          <h3>Vagyon</h3>
          <span class="chip">💰 Money</span>
        </div>
        <div class="big">{{ formatMoney(profile.money) }}</div>
        <div class="muted">Játékbeli egyenleg</div>
      </div>

      <!-- MISSION -->
      <div class="card mission">
        <div class="card-head">
          <h3>Mission</h3>
          <span class="chip">🎯 Progress</span>
        </div>

        <div class="row">
          <span class="muted">Szint:</span>
          <b>{{ profile.missionLevel }}</b>
        </div>

        <div class="bar">
          <div class="bar-fill" :style="{ width: progressPercent + '%' }"></div>
        </div>

        <div class="row spread">
          <span class="muted">Kész:</span>
          <b>{{ progressPercent }}%</b>
        </div>
      </div>

      <!-- EXTRA STÁTUSZ -->
      <div class="card status">
        <div class="card-head">
          <h3>Státusz</h3>
          <span class="chip">⭐ Demo</span>
        </div>

        <div class="row spread">
          <span class="muted">Rang:</span>
          <b>{{ profile.rank }}</b>
        </div>

        <div class="row spread">
          <span class="muted">Hírnév:</span>
          <b>{{ profile.reputation }}</b>
        </div>

        <div class="hint">
          Később ide jöhet: inventory, terület, fegyver tier, stb.
        </div>
      </div>

      <!-- TEENDŐK -->
      <div class="card todos">
        <div class="card-head">
          <h3>Teendők</h3>
          <span class="chip">📝 Tasks</span>
        </div>

        <ul class="list">
          <li v-for="t in profile.todos" :key="t.id" class="item">
            <span class="dot" :class="{ done: t.done }"></span>
            <span class="text" :class="{ done: t.done }">{{ t.text }}</span>
          </li>
        </ul>
      </div>
    </div>

    <div v-else class="errorbox">
      Nincs adat megjelenítésre.
    </div>
  </section>
</template>

<script setup>
import { onMounted, onUnmounted, ref, computed } from "vue";
import { useRouter } from "vue-router";

const router = useRouter();

const loading = ref(true);
const profile = ref(null);
const errorMsg = ref("");

// ✅ API base: .env-ben állítható (local + production)
const API_BASE = (import.meta.env.VITE_API_BASE || "").replace(/\/$/, "");
const PROFILE_URL = API_BASE ? `${API_BASE}/api/player/me` : "";

// ✅ OFFLINE DEV kapcsoló .env.local-ból
const devOffline = computed(() => import.meta.env.VITE_DEV_OFFLINE === "true");

// Token és admin felismerés
const token = () => localStorage.getItem("game_token");
const isAdmin = computed(() => token() === "TEMP_ADMIN_TOKEN");

// Mission progress %-ban
const progressPercent = computed(() => {
  if (!profile.value) return 0;
  const p = Number(profile.value.missionProgress || 0);
  return Math.max(0, Math.min(100, Math.round(p * 100)));
});

function formatMoney(n) {
  const num = Number(n || 0);
  return num.toLocaleString("hu-HU") + " $";
}

function safeUsernameFromLocalStorage() {
  try {
    const raw = localStorage.getItem("game_user");
    if (!raw) return null;
    const u = JSON.parse(raw);
    return u?.username || u?.userName || u?.name || u?.displayName || null;
  } catch {
    return null;
  }
}

function buildAdminMock() {
  return {
    username: "admin",
    money: 999999,
    missionLevel: 99,
    missionProgress: 0.78,
    rank: "Cartel Boss",
    reputation: "Legendás",
    todos: [
      { id: 1, text: "Admin panel UI demo", done: true },
      { id: 2, text: "Mission progress csík teszt", done: false },
      { id: 3, text: "Teendők lista finomhangolás", done: false },
    ],
  };
}

function buildDevMock(username = "DEV_USER") {
  return {
    username,
    money: 12500,
    missionLevel: 4,
    missionProgress: 0.33,
    rank: "Rookie",
    reputation: "Ismeretlen",
    todos: [
      { id: 1, text: "Backend offline → mock adatok", done: false },
      { id: 2, text: "Profil UI szerkesztés", done: true },
    ],
  };
}

// ====== LIVE FRISSÍTÉS ======
const POLL_MS = 4000;
let pollTimer = null;
let inFlight = false;
let abortCtl = null;

function canUseBackend(t) {
  return !!t && !devOffline.value && t !== "TEMP_ADMIN_TOKEN" && !!PROFILE_URL;
}

async function loadProfile({ silent = false } = {}) {
  errorMsg.value = "";

  const t = token();
  if (!t) {
    router.push("/");
    return;
  }

  // ✅ OFFLINE DEV vagy ADMIN -> mock (csak ezekben az esetekben!)
  if (devOffline.value || t === "TEMP_ADMIN_TOKEN") {
    if (!silent) loading.value = true;
    const name = safeUsernameFromLocalStorage();
    profile.value = t === "TEMP_ADMIN_TOKEN" ? buildAdminMock() : buildDevMock(name || "DEV_USER");
    if (!silent) loading.value = false;
    return;
  }

  // ✅ ÉLES módban kötelező az API_BASE
  if (!PROFILE_URL) {
    profile.value = null;
    errorMsg.value = "Hiányzik a VITE_API_BASE beállítás (build előtt állítsd be).";
    loading.value = false;
    return;
  }

  if (inFlight) return;
  inFlight = true;

  try {
    if (abortCtl) abortCtl.abort();
  } catch {}
  abortCtl = new AbortController();

  if (!silent) loading.value = true;

  try {
    const res = await fetch(PROFILE_URL, {
      method: "GET",
      headers: {
        Authorization: `Bearer ${t}`,
      },
      signal: abortCtl.signal,
      cache: "no-store",
    });

    if (res.status === 401) {
      localStorage.removeItem("game_token");
      localStorage.removeItem("game_user");
      router.push("/");
      return;
    }

    const data = await res.json().catch(() => ({}));

    if (!res.ok) {
      // ✅ NINCS DEV MOCK fallback! Mutassunk hibát, különben mindig 12500 lesz.
      profile.value = null;
      errorMsg.value = `Backend hiba: ${res.status} ${data?.error || data?.message || ""}`.trim();
      return;
    }

    profile.value = {
      rank: "Player",
      reputation: "Normál",
      todos: [],
      ...data,
    };
  } catch (e) {
    if (e?.name === "AbortError") return;

    profile.value = null;
    errorMsg.value = "Nem sikerült elérni a backendet (network/CORS).";
  } finally {
    inFlight = false;
    if (!silent) loading.value = false;
  }
}

function startPolling() {
  const t = token();
  if (!canUseBackend(t)) return;

  stopPolling();
  pollTimer = setInterval(() => {
    loadProfile({ silent: true });
  }, POLL_MS);
}

function stopPolling() {
  if (pollTimer) clearInterval(pollTimer);
  pollTimer = null;
}

function onVisibilityOrFocus() {
  const t = token();
  if (!canUseBackend(t)) return;
  loadProfile({ silent: true });
}

function logout() {
  stopPolling();
  try {
    if (abortCtl) abortCtl.abort();
  } catch {}
  localStorage.removeItem("game_token");
  localStorage.removeItem("game_user");
  router.push("/");
}

onMounted(async () => {
  await loadProfile({ silent: false });
  startPolling();

  window.addEventListener("focus", onVisibilityOrFocus);
  document.addEventListener("visibilitychange", onVisibilityOrFocus);
});

onUnmounted(() => {
  stopPolling();
  try {
    if (abortCtl) abortCtl.abort();
  } catch {}
  window.removeEventListener("focus", onVisibilityOrFocus);
  document.removeEventListener("visibilitychange", onVisibilityOrFocus);
});
</script>

<style scoped>
.wrap {
  max-width: 1100px;
  margin: 90px auto 40px;
  padding: 0 16px;
  color: white;
}

.top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  margin-bottom: 18px;
}

.title h1 {
  margin: 0;
  font-size: 34px;
}

.sub {
  margin: 6px 0 0;
  opacity: 0.85;
}

.badge {
  margin-left: 10px;
  font-size: 12px;
  padding: 4px 10px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,0.15);
  background: rgba(255, 71, 87, 0.18);
}
.badge-user {
  background: rgba(120, 200, 255, 0.15);
}
.badge-dev {
  background: rgba(255, 210, 120, 0.15);
}

.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 14px;
}

.card {
  border-radius: 18px;
  padding: 16px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(0,0,0,0.45);
  backdrop-filter: blur(6px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.35);
}

.card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
}

.chip {
  font-size: 12px;
  padding: 4px 10px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,0.12);
  background: rgba(255,255,255,0.06);
  opacity: 0.9;
}

.muted { opacity: 0.75; }
.big {
  font-size: 34px;
  font-weight: 800;
  margin: 6px 0 2px;
}

.row { display: flex; gap: 10px; align-items: center; }
.spread { justify-content: space-between; }

.money { grid-column: span 4; }
.mission { grid-column: span 5; }
.status { grid-column: span 3; }
.todos { grid-column: span 12; }

.bar {
  height: 12px;
  border-radius: 999px;
  background: rgba(255,255,255,0.10);
  overflow: hidden;
  margin: 10px 0 10px;
}
.bar-fill {
  height: 100%;
  border-radius: 999px;
  background: linear-gradient(90deg, rgba(255,71,87,0.95), rgba(255,130,70,0.95));
  transition: width 250ms ease;
}

.list {
  list-style: none;
  padding: 0;
  margin: 8px 0 0;
  display: grid;
  gap: 10px;
}

.item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 14px;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255,255,255,0.25);
}
.dot.done { background: rgba(80, 255, 170, 0.85); }

.text.done {
  opacity: 0.65;
  text-decoration: line-through;
}

.hint {
  margin-top: 10px;
  font-size: 13px;
  opacity: 0.7;
}

.btn {
  padding: 10px 14px;
  border-radius: 14px;
  border: none;
  cursor: pointer;
  font-weight: 700;
}
.btn.ghost {
  background: rgba(255,255,255,0.06);
  color: white;
  border: 1px solid rgba(255,255,255,0.12);
}

.loading {
  padding: 18px;
  border-radius: 16px;
  background: rgba(0,0,0,0.4);
  border: 1px solid rgba(255,255,255,0.10);
}

.errorbox {
  padding: 18px;
  border-radius: 16px;
  background: rgba(255, 71, 87, 0.10);
  border: 1px solid rgba(255, 71, 87, 0.25);
}
</style>
