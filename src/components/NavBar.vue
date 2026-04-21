<template>
  <nav class="nav">
    <div class="inner">
      <div class="brand">
        <img src="../assets/logo.png" alt="The Medellín Empire logo" class="brand-logo" />
        <span>The Medellin Empire</span>
      </div>

      <div class="spacer"></div>

      <div class="nav-links">
        <RouterLink class="home-link" to="/">Home</RouterLink>
        <RouterLink to="/install">Telepítési útmutató</RouterLink>
        <RouterLink to="/contact">Kapcsolat</RouterLink>

        <!-- PROFIL ICON -->
        <button class="profile-wrapper" type="button" @click.stop="handleProfileClick" aria-label="Profil">
          <svg class="profile-icon" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
            <path
              d="M12 12c2.7 0 4.8-2.1 4.8-4.8S14.7 2.4 12 2.4 7.2 4.5 7.2 7.2 9.3 12 12 12zm0 2.4c-3.2 0-9.6 1.6-9.6 4.8V22h19.2v-2.8c0-3.2-6.4-4.8-9.6-4.8z"
            />
          </svg>
        </button>
      </div>
    </div>
  </nav>

  <!-- LOGIN MODAL -->
  <div v-if="showAuthModal" class="modal-overlay" @click="closeAuthModal">
    <div class="modal" @click.stop>
      <div class="modal-top">
        <div>
          <h3>Bejelentkezés</h3>
          <p class="subtitle">Lépj be a fiókodba és folytasd a játékot.</p>
        </div>
        <button class="close-btn" type="button" @click="closeAuthModal" aria-label="Bezárás">✕</button>
      </div>

      <form class="form" @submit.prevent="handleLogin">
        <div class="field">
          <label>Felhasználónév</label>
          <input v-model="loginUser" type="text" placeholder="pl. Béla" required />
        </div>

        <div class="field">
          <label>Jelszó</label>
          <input v-model="loginPass" type="password" placeholder="••••••••" required />
        </div>

        <button class="primary" type="submit">Belépés</button>

        <!-- opcionális: státusz megjelenítés -->
        <p v-if="statusText" class="status">{{ statusText }}</p>

        <div class="divider"></div>
        <p class="hint">
          Nincs fiókod?
          <a href="/downloads/TME_Installer.exe" class="download-link" download>
            Töltsd le a játékot
          </a>
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
import { RouterLink, useRouter } from "vue-router";

const router = useRouter();

// UI állapotok
const showAuthModal = ref(false);
const mode = ref("login");
const statusText = ref("");

// Input mezők
const loginUser = ref("");
const loginPass = ref("");

function openAuthModal() {
  showAuthModal.value = true;
  mode.value = "login";
  statusText.value = "";
}

function closeAuthModal() {
  showAuthModal.value = false;
}

function handleProfileClick() {
  const t = localStorage.getItem("game_token");
  if (t) {
    router.push("/profile");
  } else {
    openAuthModal();
  }
}

async function handleLogin() {
  try {
    statusText.value = "Bejelentkezés...";

    // 1. FormData létrehozása (a C# backend [FromForm] attribútumot vár)
    const formData = new FormData();
    formData.append("username", loginUser.value);
    formData.append("password", loginPass.value);

    // 2. Kérés küldése a SOMEE-s címre (NEM NYÚLTAM HOZZÁ)
    const res = await fetch("http://themedellinasp.somee.com/api/auth/login", {
      method: "POST",
      body: formData
    });

    // 3. Válasz értelmezése
    const data = await res.json();

    if (!res.ok) {
      console.error("Szerver hiba:", data);
      statusText.value = data.error || "Hiba történt";
      alert(data.error || "Sikertelen bejelentkezés!");
      return;
    }

    // 4. Sikeres belépés: adatok mentése
    localStorage.setItem("game_token", data.token);
    localStorage.setItem("game_user", JSON.stringify(data.user));

    alert("Sikeres belépés!");
    closeAuthModal();

    // ✅ ÖSSZEHANGOLÁS: Reload helyett profil oldal
    router.push("/profile");
  } catch (e) {
    console.error("Kapcsolódási hiba:", e);
    statusText.value = "Hálózati hiba történt.";
    alert("Nem sikerült elérni a szervert! Ellenőrizd a CORS beállításokat a backendben.");
  }
}

// Billentyűzet esemény az ESC gombhoz
function onKey(e) {
  if (e.key === "Escape") closeAuthModal();
}

onMounted(() => window.addEventListener("keydown", onKey));
onBeforeUnmount(() => window.removeEventListener("keydown", onKey));
</script>

<style scoped>
/* BRAND */
.brand {
  display: flex;
  align-items: center;
  gap: 0.55rem;
}

.brand-logo {
  width: 65px;
  height: 65px;
}

/* PROFILE BUTTON */
.profile-wrapper {
  margin-left: 14px;
  cursor: pointer;
  background: transparent;
  border: none;
  padding: 6px;
  border-radius: 10px;
  transition: 0.15s;
}
.profile-wrapper:hover {
  background: rgba(255, 255, 255, 0.06);
}

.profile-icon {
  width: 26px;
  height: 26px;
  color: white;
  opacity: 0.95;
}

/* OVERLAY */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: radial-gradient(1200px 600px at 50% 35%, rgba(60, 120, 255, 0.14), rgba(0, 0, 0, 0.92)),
    linear-gradient(160deg, rgba(8, 15, 40, 0.97), rgba(4, 10, 30, 0.98), rgba(0, 0, 0, 0.98));
  backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}

/* MODAL */
.modal {
  width: min(460px, calc(100vw - 26px));
  border-radius: 18px;
  padding: 18px;
  color: white;
  background: rgba(15, 15, 20, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.04),
    0 30px 90px rgba(0, 0, 0, 0.9),
    0 0 55px rgba(80, 120, 255, 0.18);
}

/* HEADER */
.modal-top {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 12px;
}

.modal-top h3 {
  margin: 0;
  font-size: 20px;
  letter-spacing: 0.2px;
}

.subtitle {
  margin: 6px 0 0;
  color: rgba(255, 255, 255, 0.7);
  font-size: 13px;
}

.close-btn {
  background: transparent;
  border: none;
  color: rgba(255, 255, 255, 0.85);
  cursor: pointer;
  font-size: 18px;
  padding: 6px 10px;
  border-radius: 10px;
  transition: 0.15s;
}
.close-btn:hover {
  background: rgba(255, 255, 255, 0.06);
  color: white;
}

/* FORM */
.form {
  margin-top: 14px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.field label {
  display: block;
  margin-bottom: 6px;
  color: rgba(255, 255, 255, 0.75);
  font-size: 13px;
}

.field input {
  width: 100%;
  padding: 11px 12px;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.08);
  background: rgba(255, 255, 255, 0.06);
  color: white;
  outline: none;
  transition: 0.15s;
}

.field input:focus {
  border-color: rgba(80, 120, 255, 0.7);
  box-shadow: 0 0 0 3px rgba(80, 120, 255, 0.18);
}

/* BUTTON */
.primary {
  margin-top: 6px;
  width: 100%;
  border: none;
  padding: 12px;
  border-radius: 14px;
  color: white;
  font-weight: 900;
  letter-spacing: 0.2px;
  cursor: pointer;
  background: linear-gradient(90deg, rgba(255, 77, 90, 0.95), rgba(255, 60, 120, 0.92));
  box-shadow: 0 18px 45px rgba(255, 77, 90, 0.22);
  transition: 0.15s;
}

.primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 24px 60px rgba(255, 77, 90, 0.28);
}

.status {
  margin: 2px 0 0;
  text-align: center;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.75);
}

.divider {
  height: 1px;
  background: rgba(255, 255, 255, 0.08);
  margin: 6px 0 2px;
}

.hint {
  text-align: center;
  font-size: 13px;
  line-height: 1.35;
  color: rgba(255, 255, 255, 0.72);
  margin: 0;
}

.download-link {
  color: #ff4d5a;
  font-weight: bold;
  text-decoration: none;
  transition: 0.15s;
}

.download-link:hover {
  text-decoration: underline;
  color: #ff6b75;
}
</style>
