<template>
  <div class="foods-page">
    <AppNavbar />

    <div class="container custom-container py-4">
      <!-- Header -->
      <div class="header-section mb-4 text-center text-md-start">
        <h2 class="page-title animate-fade-down">{{ texts.header }}</h2>
        <p class="text-muted current-date animate-fade-down delay-1">{{ currentDate }}</p>
      </div>

      <!-- Search & Filter Section -->
      <div class="glass-panel mb-5 p-3 animate-fade-up">
        <div class="row g-3 align-items-center">
          <!-- Category Buttons -->
          <div class="col-12 col-md-auto d-flex justify-content-center justify-content-md-start gap-2">
            <button
              class="btn category-btn"
              :class="{ active: category === 'makanan' }"
              @click="setCategory('makanan')"
            >
              <i class="fas fa-utensils me-2"></i> Makanan
            </button>
            <button
              class="btn category-btn"
              :class="{ active: category === 'minuman' }"
              @click="setCategory('minuman')"
            >
              <i class="fas fa-coffee me-2"></i> Minuman
            </button>
          </div>

          <!-- Search Bar -->
          <div class="col-12 col-md">
            <div class="search-wrapper">
              <i class="fas fa-search search-icon"></i>
              <input
                v-model="search"
                type="text"
                class="form-control search-input"
                :placeholder="texts.searchPlaceholder"
                @input="filterItems"
              />
            </div>
          </div>
        </div>
      </div>

      <!-- Product Grid -->
      <div class="row g-4">
        <div 
          class="col-12 col-sm-6 col-lg-4 col-xl-3 animate-fade-up" 
          v-for="(item, index) in products" 
          :key="item.id"
          :style="{ animationDelay: `${index * 50}ms` }"
        >
          <CardProduct
            :product="item"
            :mejaList="mejaList"
            @orderPlaced="handleOrder"
            class="h-100"
          >
            <template #actions>
              <div class="d-flex gap-2 mt-3">
                <button class="btn btn-sm btn-light text-warning flex-grow-1 rounded-pill" @click="openEditModal(item)">
                  <i class="fas fa-pen"></i> Edit
                </button>
                <button class="btn btn-sm btn-light text-danger flex-grow-1 rounded-pill" @click="deleteMenu(item.id)">
                  <i class="fas fa-trash"></i> Hapus
                </button>
              </div>
            </template>
          </CardProduct>
        </div>
      </div>
      
      <!-- Empty State -->
      <div v-if="products.length === 0" class="text-center py-5 animate-fade-up">
        <div class="empty-icon mb-3">🍽️</div>
        <h4 class="text-muted">Menu tidak ditemukan</h4>
      </div>
    </div>

    <!-- Chatbot Widget -->
    <div class="chatbot-widget">
      <!-- Chat Window -->
      <div v-if="isChatOpen" class="chat-window shadow-lg animate-pop">
        <div class="chat-header">
          <div class="d-flex align-items-center gap-2">
            <div class="bot-avatar">
              <i class="fas fa-robot"></i>
            </div>
            <div>
              <h6 class="m-0 fw-bold">Kulineran Bot</h6>
              <small class="text-white-50">Online</small>
            </div>
          </div>
          <button class="btn-close-chat" @click="toggleChat">
            <i class="fas fa-times"></i>
          </button>
        </div>
        
        <div class="chat-body" ref="chatBody">
          <div v-for="(msg, idx) in chatMessages" :key="idx" class="chat-message" :class="msg.sender">
            <div class="message-content">{{ msg.text }}</div>
            <small class="message-time">{{ msg.time }}</small>
          </div>
        </div>

        <div class="chat-footer">
          <input 
            v-model="chatInput" 
            @keyup.enter="sendMessage"
            type="text" 
            placeholder="Tanya sesuatu..." 
            class="form-control chat-input"
          />
          <button class="btn-send" @click="sendMessage">
            <i class="fas fa-paper-plane"></i>
          </button>
        </div>
      </div>

      <!-- Floating Button -->
      <button class="btn-fab shadow-lg animate-bounce" @click="toggleChat">
        <i class="fas" :class="isChatOpen ? 'fa-times' : 'fa-comment-dots'"></i>
      </button>
    </div>

    <!-- Modal Edit/Add -->
    <div v-if="showModal" class="modal-backdrop-custom">
      <div class="modal-content-custom shadow-lg animate-pop">
        <div class="modal-header border-bottom pb-3 mb-3 d-flex justify-content-between align-items-center">
          <h5 class="fw-bold m-0">{{ editMode ? texts.editMenu : texts.addMenu }}</h5>
          <button class="btn-close" @click="closeModal"></button>
        </div>

        <div class="modal-body">
          <div class="form-group mb-3">
            <label class="small fw-bold text-muted mb-1">{{ texts.name }} (ID)</label>
            <input v-model="form.nama" type="text" class="form-control rounded-pill" />
          </div>

          <div class="form-group mb-3">
            <label class="small fw-bold text-muted mb-1">{{ texts.name }} (EN)</label>
            <input v-model="form.nama_en" type="text" class="form-control rounded-pill" />
          </div>

          <div class="row">
            <div class="col-6 mb-3">
              <label class="small fw-bold text-muted mb-1">{{ texts.price }}</label>
              <input v-model.number="form.harga" type="number" class="form-control rounded-pill" />
            </div>
            <div class="col-6 mb-3">
              <label class="small fw-bold text-muted mb-1">{{ texts.type }}</label>
              <select v-model="form.type" class="form-select rounded-pill">
                <option value="makanan">Makanan</option>
                <option value="minuman">Minuman</option>
              </select>
            </div>
          </div>

          <div class="form-group mb-3">
            <label class="small fw-bold text-muted mb-1">{{ texts.imageUrl }}</label>
            <input v-model="form.gambar" type="text" class="form-control rounded-pill" />
          </div>
        </div>

        <div class="modal-footer pt-3 border-top d-flex justify-content-end gap-2">
          <button class="btn btn-light rounded-pill px-4" @click="closeModal">{{ texts.cancel }}</button>
          <button class="btn btn-primary rounded-pill px-4" @click="saveMenu">{{ texts.save }}</button>
        </div>
      </div>
    </div>

    <!-- Toast Notification -->
    <div v-if="showToast" class="toast-notification shadow-lg animate-slide-up">
      <div class="d-flex align-items-center gap-3">
        <div class="toast-icon bg-success text-white">
          <i class="fas fa-check"></i>
        </div>
        <div class="flex-grow-1">
          <h6 class="m-0 fw-bold">Berhasil Ditambahkan!</h6>
          <small class="text-muted">{{ lastAddedItem }} masuk keranjang.</small>
        </div>
        <button class="btn btn-sm btn-primary rounded-pill px-3" @click="$router.push('/cart')">
          Lihat Keranjang
        </button>
      </div>
    </div>

  </div>
</template>

<script>
import AppNavbar from "@/components/AppNavbar.vue";
import CardProduct from "@/components/CardProduct.vue";

export default {
  name: "HomeView",
  components: { AppNavbar, CardProduct },

  data() {
    return {
      products: [],
      search: "",
      category: "makanan",
      currentDate: "",
      totalMeja: 20,
      mejaList: [],
      language: "id",
      texts: {},

      translations: {
        id: {
          header: "Mau Makan Apa Hari Ini? 😋",
          searchPlaceholder: "Cari menu favoritmu...",
          editMenu: "Edit Menu",
          addMenu: "Tambah Menu",
          save: "Simpan",
          cancel: "Batal",
          name: "Nama Menu",
          price: "Harga",
          type: "Tipe",
          imageUrl: "URL Gambar",
          orderAlert: "Pesanan",
          qty: "Jumlah",
          tableNo: "No Meja",
          note: "Keterangan"
        }
      },

      allItems: [
        { id: 1, kode: "K-01", nama: "Sate Ayam", nama_en: "Chicken Satay", harga: 16000, is_ready: true, gambar: "sate-ayam.jpg", type: "makanan" },
        { id: 2, kode: "K-01", nama: "Bakmie Mewah", nama_en: "Luxury Noodles", harga: 17000, is_ready: true, gambar: "bakmie.jpg", type: "makanan" },
        { id: 3, kode: "K-01", nama: "Lontong Ayam", nama_en: "Chicken Rice Cake", harga: 10000, is_ready: true, gambar: "lontong-opor-ayam.jpg", type: "makanan" },
        { id: 4, kode: "K-01", nama: "Kentang Goreng", nama_en: "French Fries", harga: 20000, is_ready: true, gambar: "kentang-goreng.jpg", type: "makanan" },
        { id: 5, kode: "K-06", nama: "Pangsit Ayam", nama_en: "Chicken Wonton", harga: 16000, is_ready: true, gambar: "pangsit.jpg", type: "makanan" },
        { id: 6, kode: "K-06", nama: "Nasi Ayam Geprek", nama_en: "Smashed Chicken Rice", harga: 15000, is_ready: true, gambar: "nasi-ayam-geprek.jpg", type: "makanan" },
        { id: 7, kode: "K-02", nama: "Nasi Goreng Telur", nama_en: "Fried Rice with Egg", harga: 14000, is_ready: true, gambar: "nasi-goreng-telor.jpg", type: "makanan" },
        { id: 8, kode: "K-03", nama: "Nasi Rames", nama_en: "Mixed Rice", harga: 12000, is_ready: true, gambar: "nasi-rames.jpg", type: "makanan" },
        { id: 9, kode: "K-04", nama: "Mie Ayam Bakso", nama_en: "Chicken Noodle with Meatballs", harga: 14000, is_ready: true, gambar: "mie-ayam-bakso.jpg", type: "makanan" },
        { id: 10, kode: "K-05", nama: "Mie Goreng", nama_en: "Fried Noodles", harga: 13000, is_ready: true, gambar: "mie-goreng.jpg", type: "makanan" },
        { id: 11, kode: "K-06", nama: "Bakso", nama_en: "Meatballs", harga: 10000, is_ready: true, gambar: "bakso.jpg", type: "makanan" },
        { id: 101, kode: "M-01", nama: "Es Teh", nama_en: "Iced Tea", harga: 5000, is_ready: true, gambar: "es-teh.jpg", type: "minuman" },
        { id: 102, kode: "M-02", nama: "Es Jeruk", nama_en: "Iced Orange", harga: 7000, is_ready: true, gambar: "es-jeruk.jpg", type: "minuman" },
        { id: 103, kode: "M-02", nama: "Coffe Late", nama_en: "Coffee Latte", harga: 15000, is_ready: true, gambar: "cofe-late.jpg", type: "minuman" },
        { id: 104, kode: "M-03", nama: "Jus Alpukat", nama_en: "Avocado Juice", harga: 12000, is_ready: true, gambar: "jus-alpukat.jpg", type: "minuman" },
        { id: 105, kode: "M-04", nama: "Kopi Hitam", nama_en: "Black Coffee", harga: 8000, is_ready: true, gambar: "kopi-hitam.jpg", type: "minuman" }
      ],

      showModal: false,
      editMode: false,
      form: {
        id: null,
        nama: "",
        nama_en: "",
        harga: 0,
        type: "makanan",
        gambar: ""
      },

      // Chatbot State
      isChatOpen: false,
      chatInput: "",
      chatMessages: [
        { text: "Halo! Ada yang bisa saya bantu? 🤖", sender: "bot", time: this.getCurrentTime() }
      ],

      // Toast State
      showToast: false,
      lastAddedItem: "",
      toastTimer: null
    };
  },

  methods: {
    filterItems() {
      let filtered = this.allItems.filter(item => item.type === this.category);

      if (this.search.trim() !== "") {
        filtered = filtered.filter(item => {
          const name = this.language === "id" ? item.nama : item.nama_en;
          return name.toLowerCase().includes(this.search.toLowerCase());
        });
      }

      this.setProducts(filtered);
    },

    setCategory(cat) {
      this.category = cat;
      this.filterItems();
    },

    setProducts(data) {
      this.products = data.map(item => ({
        ...item,
        nama: this.language === "id" ? item.nama : item.nama_en
      }));
    },

    setCurrentDate() {
      this.currentDate = new Date().toLocaleDateString("id-ID", {
        weekday: "long", year: "numeric", month: "long", day: "numeric"
      });
    },

    initMejaList() {
      this.mejaList = Array.from({ length: this.totalMeja }, (_, i) => i + 1);
    },

    handleOrder(orderDetail) {
      // Add to cart logic (simulated)
      const cart = JSON.parse(localStorage.getItem("cart")) || [];
      const existingItem = cart.find(i => i.id === orderDetail.product.id);
      
      if (existingItem) {
        existingItem.jumlah += orderDetail.jumlah;
      } else {
        cart.push({ ...orderDetail.product, jumlah: orderDetail.jumlah, keterangan: orderDetail.keterangan, noMeja: orderDetail.noMeja });
      }
      
      localStorage.setItem("cart", JSON.stringify(cart));
      window.dispatchEvent(new Event("storage")); // Update navbar cart count

      // Show Toast
      this.lastAddedItem = orderDetail.product.nama;
      this.showToast = true;
      
      if (this.toastTimer) clearTimeout(this.toastTimer);
      this.toastTimer = setTimeout(() => {
        this.showToast = false;
      }, 4000);
    },

    openEditModal(item) {
      this.editMode = true;
      this.form = { ...item };
      this.showModal = true;
    },

    closeModal() {
      this.showModal = false;
    },

    saveMenu() {
      if (!this.form.nama || !this.form.harga) {
        alert("Nama dan harga wajib diisi!");
        return;
      }

      if (this.editMode) {
        const index = this.allItems.findIndex(i => i.id === this.form.id);
        if (index !== -1) this.allItems[index] = { ...this.form };
      } else {
        const newId = Math.max(...this.allItems.map(i => i.id)) + 1;
        this.allItems.push({ ...this.form, id: newId });
      }

      this.filterItems();
      this.showModal = false;
    },

    deleteMenu(id) {
      if (!confirm("Yakin ingin menghapus menu ini?")) return;

      this.allItems = this.allItems.filter(item => item.id !== id);
      this.filterItems();
      this.showModal = false;
    },

    loadLanguage() {
      this.texts = this.translations["id"];
      this.setProducts(this.allItems.filter(i => i.type === this.category));
      this.setCurrentDate();
    },

    // Chatbot Methods
    toggleChat() {
      this.isChatOpen = !this.isChatOpen;
      if (this.isChatOpen) {
        this.$nextTick(() => this.scrollToBottom());
      }
    },
    
    sendMessage() {
      if (!this.chatInput.trim()) return;
      
      // User message
      this.chatMessages.push({
        text: this.chatInput,
        sender: "user",
        time: this.getCurrentTime()
      });
      
      const userText = this.chatInput.toLowerCase();
      this.chatInput = "";
      this.$nextTick(() => this.scrollToBottom());

      // Simple Auto-reply Logic
      setTimeout(() => {
        let reply = "Maaf, saya belum mengerti. Coba tanya tentang menu atau promo!";
        
        if (userText.includes("halo") || userText.includes("hi")) {
          reply = "Halo juga! Mau pesan apa hari ini?";
        } else if (userText.includes("menu")) {
          reply = "Kami punya banyak menu enak! Cek kategori Makanan dan Minuman ya.";
        } else if (userText.includes("promo")) {
          reply = "Saat ini belum ada promo khusus, tapi harga kami sangat terjangkau kok! 😉";
        } else if (userText.includes("buka") || userText.includes("jam")) {
          reply = "Kami buka setiap hari dari jam 10:00 - 22:00 WIB.";
        }

        this.chatMessages.push({
          text: reply,
          sender: "bot",
          time: this.getCurrentTime()
        });
        this.$nextTick(() => this.scrollToBottom());
      }, 1000);
    },

    getCurrentTime() {
      const now = new Date();
      return `${now.getHours()}:${String(now.getMinutes()).padStart(2, '0')}`;
    },

    scrollToBottom() {
      const container = this.$refs.chatBody;
      if (container) container.scrollTop = container.scrollHeight;
    }
  },

  mounted() {
    this.loadLanguage();
    this.initMejaList();
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

.foods-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Poppins', sans-serif;
  padding-bottom: 80px; /* Space for footer/fab */
}

.custom-container {
  max-width: 1200px;
}

.page-title {
  font-weight: 800;
  color: #2d3748;
  background: -webkit-linear-gradient(45deg, #1a202c, #4a5568);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* Glass Panel */
.glass-panel {
  background: rgba(255, 255, 255, 0.7);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.05);
}

/* Category Buttons */
.category-btn {
  background: white;
  border: none;
  color: #4a5568;
  padding: 10px 24px;
  border-radius: 50px;
  font-weight: 600;
  transition: all 0.3s ease;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
}

.category-btn:hover, .category-btn.active {
  background: linear-gradient(90deg, #48bb78, #38a169);
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(72, 187, 120, 0.3);
}

/* Search Bar */
.search-wrapper {
  position: relative;
}

.search-input {
  border-radius: 50px;
  padding: 12px 20px 12px 45px;
  border: none;
  background: white;
  box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  transition: all 0.3s;
}

.search-input:focus {
  box-shadow: 0 0 0 3px rgba(72, 187, 120, 0.2);
  outline: none;
}

.search-icon {
  position: absolute;
  left: 18px;
  top: 50%;
  transform: translateY(-50%);
  color: #a0aec0;
}

/* Empty State */
.empty-icon {
  font-size: 4rem;
}

/* Chatbot Widget */
.chatbot-widget {
  position: fixed;
  bottom: 30px;
  right: 30px;
  z-index: 1000;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.btn-fab {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  font-size: 24px;
  cursor: pointer;
  transition: transform 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-fab:hover {
  transform: scale(1.1);
}

.chat-window {
  width: 350px;
  height: 450px;
  background: white;
  border-radius: 20px;
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  border: 1px solid rgba(0,0,0,0.1);
}

@media (max-width: 576px) {
  .chat-window {
    width: 300px;
    height: 400px;
    right: 20px;
    bottom: 90px;
  }
  .chatbot-widget {
    right: 20px;
    bottom: 20px;
  }
}

.chat-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.bot-avatar {
  width: 35px;
  height: 35px;
  background: rgba(255,255,255,0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-close-chat {
  background: none;
  border: none;
  color: white;
  font-size: 18px;
  cursor: pointer;
  opacity: 0.8;
}

.btn-close-chat:hover { opacity: 1; }

.chat-body {
  flex: 1;
  padding: 15px;
  overflow-y: auto;
  background: #f7fafc;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.chat-message {
  max-width: 80%;
  padding: 10px 15px;
  border-radius: 15px;
  font-size: 0.9rem;
  position: relative;
}

.chat-message.bot {
  align-self: flex-start;
  background: white;
  color: #2d3748;
  border-bottom-left-radius: 2px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.05);
}

.chat-message.user {
  align-self: flex-end;
  background: #667eea;
  color: white;
  border-bottom-right-radius: 2px;
  box-shadow: 0 2px 5px rgba(102, 126, 234, 0.3);
}

.message-time {
  font-size: 0.65rem;
  opacity: 0.7;
  display: block;
  margin-top: 4px;
  text-align: right;
}

.chat-footer {
  padding: 10px;
  background: white;
  border-top: 1px solid #edf2f7;
  display: flex;
  gap: 10px;
}

.chat-input {
  border-radius: 20px;
  font-size: 0.9rem;
}

.btn-send {
  background: #667eea;
  color: white;
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-send:hover { background: #764ba2; }

/* Modal Custom */
.modal-backdrop-custom {
  position: fixed; top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.5);
  backdrop-filter: blur(5px);
  display: flex; align-items: center; justify-content: center;
  z-index: 1050;
}

.modal-content-custom {
  background: white;
  width: 90%;
  max-width: 500px;
  border-radius: 20px;
  padding: 25px;
}

/* Toast Notification */
.toast-notification {
  position: fixed;
  bottom: 100px; /* Above chatbot */
  left: 50%;
  transform: translateX(-50%);
  background: white;
  border-radius: 50px;
  padding: 12px 20px;
  z-index: 2000;
  min-width: 320px;
  border: 1px solid rgba(0,0,0,0.05);
}

.toast-icon {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
}

/* Animations */
.animate-fade-down { animation: fadeDown 0.8s ease-out; }
.animate-fade-up { animation: fadeUp 0.8s ease-out; }
.animate-pop { animation: pop 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
.animate-bounce { animation: bounceIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
.animate-slide-up { animation: slideUp 0.4s ease-out; }

.delay-1 { animation-delay: 0.1s; }

@keyframes fadeDown {
  from { opacity: 0; transform: translateY(-20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pop {
  0% { transform: scale(0.9); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

@keyframes bounceIn {
  0% { transform: scale(0); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

@keyframes slideUp {
  from { opacity: 0; transform: translate(-50%, 20px); }
  to { opacity: 1; transform: translate(-50%, 0); }
}
</style>