<template>
  <div class="settings-page-white">
    <div class="container py-5">
      
      <div class="settings-card mx-auto animate-fade-up">
        <!-- Header -->
        <div class="d-flex align-items-center mb-4 border-bottom pb-3">
          <button class="btn btn-outline-dark rounded-circle me-3" @click="goBack">
            <i class="fas fa-arrow-left"></i>
          </button>
          <h2 class="m-0 fw-bold text-dark">{{ texts.title }}</h2>
        </div>

        <!-- Intro -->
        <div class="mb-4">
          <h5 class="fw-bold text-dark">{{ texts.introTitle }}</h5>
          <p class="text-muted small">
            {{ texts.introDesc }}
          </p>
        </div>

        <!-- Language Settings -->
        <div class="setting-item mb-4">
          <h6 class="text-uppercase fw-bold text-muted small mb-3">{{ texts.language }}</h6>
          <div class="d-flex gap-3">
            <button
              class="btn btn-outline-dark flex-grow-1 rounded-pill"
              :class="{ active: language === 'id' }"
              @click="setLanguage('id')"
            >
              🇮🇩 Indonesia
            </button>
            <button
              class="btn btn-outline-dark flex-grow-1 rounded-pill"
              :class="{ active: language === 'en' }"
              @click="setLanguage('en')"
            >
              🇬🇧 English
            </button>
          </div>
        </div>

        <hr class="border-secondary opacity-10 my-4">

        <!-- Privacy & Complaint -->
        <div class="d-grid gap-3">
          <button class="btn btn-light text-start d-flex justify-content-between align-items-center p-3 rounded-3 shadow-sm hover-lift" @click="showPrivacy = true">
            <span class="fw-bold text-dark"><i class="fas fa-shield-alt me-3 text-primary"></i> {{ texts.privacyTitle }}</span>
            <i class="fas fa-chevron-right text-muted"></i>
          </button>
          
          <button class="btn btn-light text-start d-flex justify-content-between align-items-center p-3 rounded-3 shadow-sm hover-lift" @click="showComplaint = true">
            <span class="fw-bold text-dark"><i class="fas fa-headset me-3 text-primary"></i> {{ texts.complainTitle }}</span>
            <i class="fas fa-chevron-right text-muted"></i>
          </button>
        </div>

      </div>

    </div>

    <!-- Modals -->
    <div v-if="showPrivacy" class="modal-backdrop-white">
      <div class="modal-content-white animate-pop">
        <div class="d-flex justify-content-between align-items-center mb-3 border-bottom pb-2">
          <h4 class="fw-bold m-0 text-dark">{{ texts.privacyTitle }}</h4>
          <button class="btn-close" @click="showPrivacy = false"></button>
        </div>
        <div class="modal-body-scroll text-muted">
          <p class="mb-3">{{ texts.privacyIntro }}</p>
          <p>{{ texts.privacyMain }}</p>
          <p class="mt-3">{{ texts.privacyFooter }}</p>
        </div>
        <div class="mt-4 text-end">
          <button class="btn btn-primary rounded-pill px-4" @click="showPrivacy = false">{{ texts.close }}</button>
        </div>
      </div>
    </div>

    <div v-if="showComplaint" class="modal-backdrop-white">
      <div class="modal-content-white animate-pop text-center position-relative p-4">
        
        <button class="btn-close position-absolute top-0 end-0 m-3" @click="showComplaint = false"></button>

        <div class="mt-3">
          <div class="icon-circle bg-primary bg-opacity-10 text-primary mx-auto mb-3">
            <i class="fas fa-headset fa-2x"></i>
          </div>
          <h4 class="fw-bold text-dark mb-2">{{ texts.complainTitle }}</h4>
          <p class="text-muted mb-4 small">
            Kami siap membantu Anda. Pilih saluran bantuan di bawah ini.
          </p>
        </div>
        
        <div class="d-grid gap-3">
          <a :href="whatsappLink" target="_blank" class="btn btn-success rounded-pill p-3 shadow-sm hover-lift">
            <i class="fab fa-whatsapp me-2"></i> WhatsApp Support
          </a>
          <a :href="emailLink" class="btn btn-outline-dark rounded-pill p-3 hover-lift">
            <i class="fas fa-envelope me-2"></i> Email Support
          </a>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
export default {
  name: "SettingsPage",
  data() {
    return {
      language: "id",
      showPrivacy: false,
      showComplaint: false,
      texts: {},
      translations: {
        id: {
          back: "Kembali",
          title: "Pengaturan",
          introTitle: "Preferensi",
          introDesc: "Sesuaikan pengalaman aplikasi Anda.",
          language: "Bahasa",
          privacyTitle: "Kebijakan Privasi",
          privacyIntro: "Di Kart's Foods, privasi Anda adalah prioritas utama kami. Kami berkomitmen untuk melindungi informasi pribadi Anda.",
          privacyMain: "Kami mengumpulkan informasi terbatas hanya untuk tujuan meningkatkan pengalaman bersantap Anda. Data tidak akan pernah dijual kepada pihak ketiga. Semua transaksi aman.",
          privacyFooter: "Dengan menggunakan aplikasi ini, Anda menyetujui kebijakan ini.",
          complainTitle: "Pusat Bantuan",
          close: "Tutup"
        },
        en: {
          back: "Back",
          title: "Settings",
          introTitle: "Preferences",
          introDesc: "Customize your app experience.",
          language: "Language",
          privacyTitle: "Privacy Policy",
          privacyIntro: "At Kart's Foods, your privacy is our top priority. We are committed to protecting your personal information.",
          privacyMain: "We collect limited information solely for enhancing your experience. Data is never sold to third parties. All transactions are secure.",
          privacyFooter: "By using this app, you agree to this policy.",
          complainTitle: "Help Center",
          close: "Close"
        }
      }
    };
  },
  computed: {
    whatsappLink() {
      return "https://wa.me/6281322233928?text=Halo,%20saya%20butuh%20bantuan.";
    },
    emailLink() {
      return "mailto:dika70287@gmail.com?subject=Bantuan%20Aplikasi";
    }
  },
  mounted() {
    const savedLang = localStorage.getItem("language");
    if (savedLang) this.language = savedLang;
    this.updateTexts();
  },
  methods: {
    goBack() {
      this.$router.back();
    },
    setLanguage(lang) {
      this.language = lang;
      localStorage.setItem("language", lang);
      this.updateTexts();
    },
    updateTexts() {
      this.texts = this.translations[this.language];
    }
  }
};
</script>

<style scoped>
.settings-page-white {
  min-height: 100vh;
  background: #f8f9fa;
  padding-top: 20px;
  font-family: 'Poppins', sans-serif;
}

.settings-card {
  max-width: 600px;
  background: white;
  border-radius: 24px;
  padding: 40px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.05);
}

.hover-lift {
  transition: transform 0.2s, box-shadow 0.2s;
}
.hover-lift:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1) !important;
}

.btn-outline-dark.active {
  background-color: #212529;
  color: white;
}

/* Modal */
.modal-backdrop-white {
  position: fixed;
  top: 0; left: 0; width: 100%; height: 100%;
  background: rgba(0,0,0,0.5);
  backdrop-filter: blur(5px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content-white {
  background: white;
  padding: 30px;
  border-radius: 24px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.1);
}

.modal-body-scroll {
  max-height: 60vh;
  overflow-y: auto;
  padding-right: 10px;
}

.icon-circle {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Animations */
.animate-fade-up { animation: fadeUp 0.5s ease-out; }
.animate-pop { animation: pop 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275); }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pop {
  0% { transform: scale(0.9); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
</style>
