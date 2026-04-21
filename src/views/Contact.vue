<template>
  <section class="container" style="padding:120px 0 100px;">
    <h1 style="margin:0 0 14px;">Kapcsolat</h1>
    <p style="color:var(--muted); max-width:820px;">
      Kérdésed/Kérésed van a The Medellin Empire-rel kapcsolatban? Írj nekünk!
    </p>

    <form
      class="contact-form"
      @submit.prevent="onSubmit"
      style="max-width:680px; display:grid; gap:8px;"
    >
      <input v-model="name" required placeholder="Neved" class="input" />
      <input v-model="email" type="email" required placeholder="Email címed" class="input" />
      <input v-model="subject" placeholder="Tárgy (opcionális)" class="input" />
      <textarea v-model="msg" required placeholder="Üzenet" rows="6" class="input"></textarea>

      <button class="btn btn-primary" type="submit" :disabled="loading">
        {{ loading ? "Küldés..." : "Küldés" }}
      </button>
    </form>

    <p v-if="sent" style="margin-top:10px; color:var(--muted);">
      Köszönjük! Hamarosan jelentkezünk.
    </p>
    <p v-if="error" style="margin-top:10px; color:#d9534f;">
      {{ error }}
    </p>
  </section>
</template>

<script setup>
import { ref } from "vue";

const name = ref("");
const email = ref("");
const subject = ref("");
const msg = ref("");

const sent = ref(false);
const loading = ref(false);
const error = ref("");

const API_BASE = (import.meta.env.VITE_TICKET_API_URL || "http://adminback.somee.com").replace(/\/$/, "");

function isValidEmail(v) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v);
}

async function onSubmit() {
  error.value = "";
  sent.value = false;

  if (!name.value.trim() || !email.value.trim() || !msg.value.trim()) {
    error.value = "Kérlek tölts ki minden mezőt.";
    return;
  }
  if (!isValidEmail(email.value)) {
    error.value = "Kérlek érvényes email címet adj meg.";
    return;
  }

  loading.value = true;

  try {
    // Debug: lásd a konzolban, hogy tényleg ezt használja-e
    console.log("Ticket API_BASE:", API_BASE);

    const res = await fetch(`${API_BASE}/api/tickets`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        name: name.value.trim(),
        email: email.value.trim(),
        subject: subject.value.trim() || "Kapcsolat",
        message: msg.value.trim(),
      }),
    });

    if (!res.ok) {
      // Nem biztos, hogy JSON-t ad vissza, ezért óvatosan
      const text = await res.text().catch(() => "");
      let msgFromServer = "";
      try {
        const json = text ? JSON.parse(text) : null;
        msgFromServer = json?.message || "";
      } catch {
        // ignore
      }
      throw new Error(msgFromServer || `Sikertelen küldés (HTTP ${res.status})`);
    }

    name.value = "";
    email.value = "";
    subject.value = "";
    msg.value = "";
    sent.value = true;
  } catch (e) {
    error.value = e?.message || "Ismeretlen hiba történt.";
  } finally {
    loading.value = false;
  }
}
</script>