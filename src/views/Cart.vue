<template>
  <div class="cart-page">
    <div class="container custom-container">
      <!-- Header Section -->
      <div class="cart-header">
        <button class="btn-back" @click="$router.back()">
          <i class="fas fa-arrow-left"></i>
          <span class="text-back">Kembali</span>
        </button>
        <h2 class="title-page">Keranjang Saya</h2>
        <p class="subtitle-page">Selesaikan pesananmu sekarang</p>
      </div>

      <!-- Empty State -->
      <div v-if="cart.length === 0" class="empty-state">
        <div class="empty-icon">🍽️</div>
        <h4 class="empty-title">Keranjang Kosong</h4>
        <p class="empty-desc">Yuk, cari makanan favoritmu dulu!</p>
        <button class="btn-explore" @click="$router.push('/foods')">Jelajahi Menu</button>
      </div>

      <div v-else class="cart-layout">
        <!-- Left Column: Cart Items -->
        <div class="cart-items-section">
          <div class="card-glass">
            <h5 class="card-header">
              <span>Item Pesanan</span>
              <span class="item-count">{{ totalQty }} Item</span>
            </h5>

            <div class="items-list">
              <div
                v-for="(item, index) in cart"
                :key="item.id ?? index"
                class="cart-item"
              >
                <div class="item-content">
                  <!-- Item Info -->
                  <div class="item-info">
                    <div class="item-header">
                      <h6 class="item-name">{{ item.nama }}</h6>
                      <span class="item-price-mobile">{{ formatRupiah(item.harga * item.jumlah) }}</span>
                    </div>
                    <p class="item-price-unit">{{ formatRupiah(item.harga) }} / porsi</p>

                    <div class="item-inputs">
                      <input
                        type="text"
                        v-model="item.keterangan"
                        placeholder="Catatan (pedas, dll)..."
                        class="input-note"
                        @change="simpanCart"
                      />
                      <input
                        type="number"
                        v-model.number="item.noMeja"
                        placeholder="No. Meja"
                        class="input-table"
                        min="1"
                        @change="simpanCart"
                      />
                    </div>
                  </div>

                  <!-- Actions -->
                  <div class="item-actions">
                    <span class="item-total-price">{{ formatRupiah(item.harga * item.jumlah) }}</span>

                    <div class="qty-control">
                      <button class="btn-qty" @click="updateQty(index, -1)">-</button>
                      <span class="qty-display">{{ item.jumlah }}</span>
                      <button class="btn-qty" @click="updateQty(index, 1)">+</button>
                    </div>

                    <button class="btn-delete" @click="hapusItem(index)">Hapus</button>
                  </div>
                </div>
              </div>
            </div>

            <div class="cart-footer">
              <button class="btn-clear" @click="hapusSemua">Kosongkan Keranjang</button>
            </div>
          </div>
        </div>

        <!-- Right Column: Checkout Form -->
        <div class="checkout-section">
          <div class="card-glass sticky-card">
            <h5 class="card-header">Informasi Pemesan</h5>

            <div class="form-group">
              <div class="input-wrapper">
                <label class="input-label">Nama Lengkap</label>
                <input
                  type="text"
                  v-model="customerName"
                  class="form-input"
                  placeholder="Masukkan nama anda"
                />
              </div>

              <div class="input-wrapper">
                <label class="input-label">Email (Untuk Struk)</label>
                <input
                  type="email"
                  v-model="customerEmail"
                  class="form-input"
                  placeholder="contoh@email.com"
                />
              </div>

              <div class="input-wrapper">
                <label class="input-label">Metode Pembayaran</label>
                <select v-model="metodePembayaran" class="form-input">
                  <option disabled value="">-- Pilih --</option>
                  <option value="QRIS">QRIS (Scan)</option>
                  <option value="CASH">Bayar di Kasir</option>
                </select>
              </div>
            </div>

            <div class="checkout-summary">
              <div class="summary-row">
                <span>Total Item</span>
                <span class="summary-value">{{ totalQty }}</span>
              </div>
              <div class="summary-row total-row">
                <span>Total Harga</span>
                <span class="total-price">{{ formatRupiah(totalHarga) }}</span>
              </div>

              <button
                class="btn-checkout"
                @click="beliSekarang"
                :disabled="loading || cart.length === 0"
              >
                <span v-if="loading" class="spinner"></span>
                {{ loading ? 'Memproses...' : 'Pesan Sekarang 🚀' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- QRIS Payment Modal (Simple White & Cool) - LOCKED -->
    <div v-if="showQrisModal" class="modal-overlay locked">
      <div class="modal-content qris-modal-white animate-pop">
        <div class="modal-header-qris border-bottom pb-3">
          <h5 class="modal-title fw-bold text-dark m-0">Pembayaran QRIS</h5>
          <!-- NO CLOSE BUTTON -->
        </div>
        
        <div class="modal-body text-center pt-4">
          <div class="alert alert-warning small mb-3">
            <i class="fas fa-exclamation-triangle me-1"></i>
            Jangan tutup halaman ini sebelum pembayaran selesai.
          </div>

          <!-- Timer -->
          <div class="timer-badge-white mb-4">
            <i class="fas fa-clock me-2 text-danger"></i>
            <span class="text-danger fw-bold">{{ formatTime(qrisTimeLeft) }}</span>
          </div>

          <!-- QR Image -->
          <div class="qris-frame mb-4">
            <img :src="qrisImg" alt="QRIS Code" class="img-fluid" />
          </div>

          <!-- Instructions -->
          <div class="payment-instruction mb-4">
            <p class="text-muted small mb-1">Scan QR di atas:</p>
            <div class="d-flex align-items-center justify-content-center gap-2 mb-2">
              <h5 class="fw-bold text-primary m-0 copy-text"></h5>
              <button class="btn btn-sm btn-light rounded-circle" title="Salin"><i class="far fa-copy"></i></button>
            </div>
            <div class="bg-light rounded p-2 d-inline-block">
              <span class="text-muted small">Total Bayar: </span>
              <strong class="text-dark">{{ formatRupiah(totalHarga) }}</strong>
            </div>
          </div>

          <button 
            class="btn btn-primary w-100 rounded-pill py-3 fw-bold shadow-sm hover-lift" 
            @click="confirmQrisPayment"
            :disabled="loading"
          >
            <span v-if="loading" class="spinner-sm me-2"></span>
            {{ loading ? 'Mengecek...' : 'Saya Sudah Bayar ✅' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Receipt Modal (Success) -->
    <div v-if="showSuccessModal" class="modal-overlay">
      <div class="modal-content">
        <div class="modal-header-success">
          <div class="success-icon"><i class="fas fa-check"></i></div>
          <h4 class="modal-title">Pesanan Berhasil!</h4>
          <p class="modal-subtitle" v-if="emailSent">Struk telah dikirim ke email anda.</p>
          <p class="modal-subtitle error" v-else>Email gagal/simulasi (Cek Console).</p>
        </div>

        <div class="modal-body">
          <div class="receipt-paper">
            <div class="receipt-header">
              <p class="receipt-brand">Kart's Foods</p>
              <p>Terima kasih telah memesan</p>
            </div>

            <div class="receipt-details">
              <div class="receipt-row"><span class="small">ID Transaksi</span><span class="bold">{{ receiptData.txnId }}</span></div>
              <div class="receipt-row"><span class="small">Nama</span><span>{{ receiptData.customerName }}</span></div>
              <div class="receipt-row"><span class="small">Tanggal</span><span>{{ receiptData.date }}</span></div>
              <div class="receipt-row"><span class="small">Metode</span><span>{{ receiptData.metodePembayaran }}</span></div>
            </div>

            <div class="receipt-items">
              <div v-for="(it, idx) in receiptData.items || []" :key="it.id ?? idx" class="receipt-item-row">
                <div>
                  <div class="bold">{{ it.nama }} x{{ it.jumlah }}</div>
                  <div class="item-desc small">{{ it.keterangan || '-' }} | Meja: {{ it.noMeja || '-' }}</div>
                </div>
                <div>{{ formatRupiah(it.harga * it.jumlah) }}</div>
              </div>
            </div>

            <div class="receipt-total">
              <span>Total</span>
              <span class="bold">{{ formatRupiah(receiptData.amount || 0) }}</span>
            </div>
          </div>

          <button class="btn-close-modal" @click="closeSuccessModal">Selesai & Kembali</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
// Import QRIS image (pastikan path ini benar sesuai upload user)
import qrisImg from "@/assets/qris.jpg";

export default {
  name: "CartPage",
  data() {
    return {
      cart: JSON.parse(localStorage.getItem("cart")) || [],
      customerName: "",
      customerEmail: "",
      metodePembayaran: "",
      backendUrl: "https://backend-kulineran-complited.vercel.app",
      qrisImg,
      loading: false,
      
      // QRIS Logic
      showQrisModal: false,
      qrisTimeLeft: 300, // 5 minutes in seconds
      qrisTimer: null,

      // Success Modal
      showSuccessModal: false,
      receiptData: {},
      emailSent: false,
      // EMAILJS CONFIGURATION
      emailServiceId: "YOUR_SERVICE_ID",
      emailTemplateId: "YOUR_TEMPLATE_ID",
    };
  },

  computed: {
    totalHarga() {
      return this.cart.reduce((t, i) => t + Number(i.harga) * Number(i.jumlah), 0);
    },
    totalQty() {
      return this.cart.reduce((t, i) => t + Number(i.jumlah), 0);
    },
  },

  mounted() {
    const user = JSON.parse(localStorage.getItem("user"));
    if (user && user.name) {
      this.customerName = user.name;
    }
    
    // Check for existing QRIS session
    this.checkQrisSession();
  },

  beforeUnmount() {
    if (this.qrisTimer) clearInterval(this.qrisTimer);
  },

  methods: {
    formatRupiah(x) {
      return new Intl.NumberFormat("id-ID", {
        style: "currency",
        currency: "IDR",
        minimumFractionDigits: 0,
      }).format(Number(x) || 0);
    },

    simpanCart() {
      localStorage.setItem("cart", JSON.stringify(this.cart));
    },

    updateQty(index, change) {
      const item = this.cart[index];
      if (!item) return;
      const newQty = Number(item.jumlah) + Number(change);
      if (newQty > 0) {
        this.$set ? this.$set(this.cart[index], "jumlah", newQty) : (this.cart[index].jumlah = newQty);
        this.simpanCart();
      } else {
        this.hapusItem(index);
      }
    },

    hapusItem(index) {
      if (confirm("Hapus item ini?")) {
        this.cart.splice(index, 1);
        this.simpanCart();
      }
    },

    hapusSemua() {
      if (confirm("Kosongkan semua keranjang?")) {
        this.cart = [];
        this.simpanCart();
      }
    },

    speakConfirmation() {
      if ("speechSynthesis" in window) {
        const text = `Halo ${this.customerName || ""}, pesanan sudah di proses mohon tunggu. Terima kasih.`;
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = "id-ID";
        utterance.rate = 0.9;
        utterance.pitch = 1;
        window.speechSynthesis.speak(utterance);
      }
    },

    generateTxnId() {
      const d = new Date();
      const pad = (n) => String(n).padStart(2, "0");
      const datePart = `${d.getFullYear()}${pad(d.getMonth() + 1)}${pad(d.getDate())}`;
      const timePart = `${pad(d.getHours())}${pad(d.getMinutes())}${pad(d.getSeconds())}`;
      const suffix = Math.floor(Math.random() * 9000) + 1000;
      return `KF-${datePart}-${timePart}-${suffix}`;
    },

    // --- QRIS LOGIC ---
    startQrisTimer(existingEndTime = null) {
      if (this.qrisTimer) clearInterval(this.qrisTimer);
      
      let endTime;
      if (existingEndTime) {
        endTime = existingEndTime;
      } else {
        endTime = Date.now() + 300000; // 5 minutes from now
        localStorage.setItem("qrisEndTime", endTime);
      }

      const updateTimer = () => {
        const now = Date.now();
        const diff = Math.ceil((endTime - now) / 1000);
        
        if (diff > 0) {
          this.qrisTimeLeft = diff;
        } else {
          this.qrisTimeLeft = 0;
          clearInterval(this.qrisTimer);
          this.closeQrisModal();
          alert("Waktu pembayaran habis. Silakan coba lagi.");
        }
      };

      updateTimer(); // Run immediately
      this.qrisTimer = setInterval(updateTimer, 1000);
    },

    checkQrisSession() {
      const savedEndTime = localStorage.getItem("qrisEndTime");
      if (savedEndTime) {
        const endTime = parseInt(savedEndTime);
        if (endTime > Date.now()) {
          // Restore session
          this.showQrisModal = true;
          this.metodePembayaran = "QRIS"; // Ensure method is set
          this.startQrisTimer(endTime);
        } else {
          // Expired
          localStorage.removeItem("qrisEndTime");
        }
      }
    },

    formatTime(seconds) {
      const m = Math.floor(seconds / 60);
      const s = seconds % 60;
      return `${m}:${s < 10 ? '0' : ''}${s}`;
    },

    closeQrisModal() {
      this.showQrisModal = false;
      if (this.qrisTimer) clearInterval(this.qrisTimer);
      localStorage.removeItem("qrisEndTime"); // Clear session
    },

    async confirmQrisPayment() {
      // Simulate verification or just proceed since user clicked "Sudah Bayar"
      this.closeQrisModal();
      await this.processOrder();
    },

    // --- ORDER LOGIC ---
    async beliSekarang() {
      if (!this.customerName.trim()) return alert("Mohon isi Nama Lengkap!");
      if (!this.customerEmail.trim() || !this.customerEmail.includes("@")) return alert("Mohon isi Email yang valid!");
      if (!this.metodePembayaran) return alert("Pilih metode pembayaran!");
      if (this.cart.some((i) => !i.noMeja)) return alert("Mohon isi Nomor Meja untuk setiap item!");

      if (this.metodePembayaran === 'QRIS') {
        this.showQrisModal = true;
        this.startQrisTimer();
      } else {
        // Cash or other methods
        await this.processOrder();
      }
    },

    async processOrder() {
      this.loading = true;
      this.emailSent = false;

      const orderData = {
        customerName: this.customerName,
        customerEmail: this.customerEmail,
        email: this.customerEmail, // Backup field
        amount: this.totalHarga,
        metodePembayaran: this.metodePembayaran,
        items: this.cart.map((item, idx) => ({
          ...item,
          id: item.id ?? idx,
          keterangan: item.keterangan || "",
          noMeja: item.noMeja,
        })),
        createdAt: new Date(),
      };

      try {
        // 1. Send to Backend
        const res = await fetch(`${this.backendUrl}/orders`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(orderData),
        });

        if (!res.ok) throw new Error("Gagal mengirim pesanan ke backend");

        const savedOrder = await res.json();

        // 2. Prepare Receipt
        this.receiptData = {
          txnId: this.generateTxnId(),
          customerName: this.customerName,
          date: new Date().toLocaleString("id-ID"),
          items: JSON.parse(JSON.stringify(this.cart)),
          amount: this.totalHarga,
          metodePembayaran: this.metodePembayaran,
        };

        // 3. Send Email (Simulation)
        if (window.emailjs) {
          if (this.emailServiceId === "YOUR_SERVICE_ID" || this.emailTemplateId === "YOUR_TEMPLATE_ID") {
            console.warn("EmailJS keys are missing. Running in SIMULATION MODE.");
            await new Promise((resolve) => setTimeout(resolve, 800));
            this.emailSent = false;
          } else {
            const emailParams = {
              to_name: this.customerName,
              to_email: this.customerEmail,
              message: `Terima kasih telah memesan! Total: ${this.formatRupiah(this.totalHarga)}. ID Transaksi: ${this.receiptData.txnId}`,
              reply_to: "kartsfoods@example.com",
            };

            try {
              await window.emailjs.send(this.emailServiceId, this.emailTemplateId, emailParams);
              this.emailSent = true;
            } catch (error) {
              console.error("Failed to send email:", error);
              this.emailSent = false;
            }
          }
        }

        // Trigger app-level event
        window.dispatchEvent(new CustomEvent("order-placed", { detail: savedOrder }));

        // Clear cart
        localStorage.removeItem("cart");
        this.cart = [];

        this.showSuccessModal = true;
        this.speakConfirmation();
      } catch (err) {
        console.error(err);
        alert("Terjadi kesalahan saat memesan. Silakan coba lagi.");
      } finally {
        this.loading = false;
      }
    },

    closeSuccessModal() {
      this.showSuccessModal = false;
      this.$router.push("/foods");
    },
  },
};
</script>

<style scoped>
/* Base Page Style */
.cart-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding-bottom: 80px;
  font-family: 'Poppins', sans-serif;
}

.custom-container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 24px;
}

/* Header */
.cart-header {
  position: relative;
  text-align: center;
  margin-bottom: 32px;
  animation: fadeIn 0.6s ease-out;
}

.btn-back {
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  background: none;
  border: none;
  color: #4a5568;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  transition: color 0.2s;
}

.btn-back:hover {
  color: #1a202c;
}

.text-back {
  display: none;
}

@media (min-width: 640px) {
  .text-back {
    display: inline;
  }
}

.title-page {
  font-size: 2rem;
  font-weight: 800;
  color: #2d3748;
  margin: 0;
  background: -webkit-linear-gradient(45deg, #1a202c, #4a5568);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.subtitle-page {
  color: #718096;
  margin-top: 4px;
  font-size: 0.95rem;
}

/* Empty State */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80px 0;
  animation: fadeUp 0.6s ease-out;
}

.empty-icon {
  font-size: 4rem;
  margin-bottom: 16px;
}

.empty-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2d3748;
  margin-bottom: 8px;
}

.empty-desc {
  color: #718096;
  margin-bottom: 24px;
}

.btn-explore {
  background: linear-gradient(90deg, #48bb78, #38a169);
  color: white;
  padding: 12px 32px;
  border-radius: 50px;
  font-weight: 700;
  border: none;
  box-shadow: 0 4px 6px rgba(72, 187, 120, 0.3);
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn-explore:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(72, 187, 120, 0.4);
}

/* Layout */
.cart-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
  animation: fadeUp 0.6s ease-out;
}

@media (min-width: 1024px) {
  .cart-layout {
    grid-template-columns: 2fr 1fr;
  }
}

/* Glass Card */
.card-glass {
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.5);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.05);
  padding: 24px;
}

.card-header {
  font-size: 1.1rem;
  font-weight: 700;
  color: #2d3748;
  margin-bottom: 16px;
  padding-bottom: 12px;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.item-count {
  font-size: 0.875rem;
  font-weight: 400;
  color: #718096;
}

/* Cart Items */
.items-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.cart-item {
  background: white;
  border-radius: 12px;
  padding: 16px;
  border: 1px solid #edf2f7;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  transition: box-shadow 0.2s;
}

.cart-item:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

.item-content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

@media (min-width: 640px) {
  .item-content {
    flex-direction: row;
  }
}

.item-info {
  flex-grow: 1;
}

.item-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 4px;
}

.item-name {
  font-size: 1.1rem;
  font-weight: 700;
  color: #2d3748;
  margin: 0;
}

.item-price-mobile {
  font-weight: 700;
  color: #38a169;
  display: inline;
}

@media (min-width: 640px) {
  .item-price-mobile {
    display: none;
  }
}

.item-price-unit {
  color: #718096;
  font-size: 0.875rem;
  margin-bottom: 12px;
}

.item-inputs {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

@media (min-width: 640px) {
  .item-inputs {
    flex-direction: row;
  }
}

.input-note, .input-table {
  background: #f7fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 8px 12px;
  font-size: 0.875rem;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.input-note:focus, .input-table:focus {
  border-color: #48bb78;
  box-shadow: 0 0 0 3px rgba(72, 187, 120, 0.1);
}

.input-note {
  width: 100%;
}

@media (min-width: 640px) {
  .input-note {
    width: 66.66%;
  }
  .input-table {
    width: 33.33%;
  }
}

/* Item Actions */
.item-actions {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid #edf2f7;
  padding-top: 12px;
}

@media (min-width: 640px) {
  .item-actions {
    flex-direction: column;
    justify-content: space-between;
    align-items: flex-end;
    border-top: none;
    padding-top: 0;
    gap: 12px;
  }
}

.item-total-price {
  display: none;
  font-weight: 700;
  color: #38a169;
  font-size: 1.1rem;
}

@media (min-width: 640px) {
  .item-total-price {
    display: block;
  }
}

.qty-control {
  display: flex;
  align-items: center;
  background: #edf2f7;
  border-radius: 50px;
  padding: 4px;
}

.btn-qty {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: white;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #4a5568;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(0,0,0,0.05);
  transition: all 0.2s;
}

.btn-qty:hover {
  color: #38a169;
  background: #f0fff4;
}

.qty-display {
  width: 32px;
  text-align: center;
  font-weight: 700;
  font-size: 0.9rem;
  color: #2d3748;
}

.btn-delete {
  background: none;
  border: none;
  color: #fc8181;
  font-size: 0.75rem;
  text-decoration: underline;
  cursor: pointer;
  transition: color 0.2s;
}

.btn-delete:hover {
  color: #e53e3e;
}

.cart-footer {
  text-align: right;
  margin-top: 24px;
}

.btn-clear {
  background: none;
  border: none;
  color: #e53e3e;
  font-weight: 500;
  font-size: 0.875rem;
  cursor: pointer;
  transition: color 0.2s;
}

.btn-clear:hover {
  color: #c53030;
}

/* Checkout Form */
.sticky-card {
  position: sticky;
  top: 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.input-wrapper {
  display: flex;
  flex-direction: column;
}

.input-label {
  font-size: 0.75rem;
  font-weight: 700;
  color: #a0aec0;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 4px;
}

.form-input {
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 12px 16px;
  font-size: 1rem;
  outline: none;
  transition: all 0.2s;
}

.form-input:focus {
  border-color: #48bb78;
  box-shadow: 0 0 0 3px rgba(72, 187, 120, 0.1);
}

.checkout-summary {
  margin-top: 32px;
  padding-top: 16px;
  border-top: 1px solid #edf2f7;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
  color: #718096;
  font-size: 0.9rem;
}

.summary-value {
  font-weight: 700;
  color: #2d3748;
}

.total-row {
  align-items: flex-end;
  margin-bottom: 24px;
}

.total-price {
  font-size: 1.5rem;
  font-weight: 800;
  color: #38a169;
}

.btn-checkout {
  width: 100%;
  background: linear-gradient(90deg, #48bb78, #2f855a);
  color: white;
  font-weight: 700;
  padding: 16px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  box-shadow: 0 4px 6px rgba(72, 187, 120, 0.3);
  transition: all 0.2s;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
}

.btn-checkout:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 12px rgba(72, 187, 120, 0.4);
}

.btn-checkout:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.spinner, .spinner-sm {
  width: 20px;
  height: 20px;
  border: 2px solid white;
  border-top-color: transparent;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.spinner-sm {
  width: 16px;
  height: 16px;
}

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  backdrop-filter: blur(4px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  padding: 16px;
  animation: fadeIn 0.3s ease-out;
}

/* Locked Modal: Prevent clicks outside */
.modal-overlay.locked {
  pointer-events: auto; /* Ensure clicks are captured */
  cursor: not-allowed;
}

.modal-content {
  background: white;
  width: 100%;
  max-width: 420px;
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
  animation: pop 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  cursor: default; /* Reset cursor inside modal */
}

.modal-header-success {
  background: #f0fff4;
  border-bottom: 1px solid #c6f6d5;
  padding: 24px;
  text-align: center;
}

.success-icon {
  width: 64px;
  height: 64px;
  background: #48bb78;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 1.8rem;
  margin: 0 auto 16px;
  box-shadow: 0 4px 12px rgba(72, 187, 120, 0.3);
}

.modal-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2d3748;
  margin: 0;
}

.modal-subtitle {
  color: #38a169;
  font-size: 0.875rem;
  margin-top: 4px;
}

.modal-subtitle.error {
  color: #ed8936;
}

.modal-body {
  padding: 24px;
  background: white;
}

/* QRIS Modal White */
.qris-modal-white {
  background: white;
  border-radius: 24px;
  padding: 24px;
  max-width: 400px;
  width: 90%;
}

.modal-header-qris {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.btn-close-x {
  background: none;
  border: none;
  font-size: 1.5rem;
  line-height: 1;
  color: #a0aec0;
  cursor: pointer;
}

.timer-badge-white {
  display: inline-flex;
  align-items: center;
  background: #fff5f5;
  padding: 8px 16px;
  border-radius: 50px;
  border: 1px solid #fed7d7;
}

.qris-frame {
  background: white;
  padding: 16px;
  border-radius: 16px;
  border: 2px dashed #e2e8f0;
  display: inline-block;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
}

.qris-frame img {
  max-width: 200px;
  border-radius: 8px;
}

.hover-lift {
  transition: transform 0.2s, box-shadow 0.2s;
}
.hover-lift:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0,0,0,0.1);
}

/* Receipt */
.receipt-paper {
  background: #f7fafc;
  border: 2px dashed #cbd5e0;
  border-radius: 12px;
  padding: 20px;
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.875rem;
  position: relative;
  margin-bottom: 24px;
}

.receipt-header {
  text-align: center;
  border-bottom: 1px solid #e2e8f0;
  padding-bottom: 16px;
  margin-bottom: 16px;
}

.receipt-brand {
  font-weight: 700;
  font-size: 1.1rem;
  color: #2d3748;
  margin: 0;
}

.receipt-header p {
  margin: 2px 0;
  color: #718096;
  font-size: 0.75rem;
}

.receipt-details {
  margin-bottom: 16px;
}

.receipt-row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 4px;
  color: #4a5568;
}

.bold {
  font-weight: 700;
  color: #2d3748;
}

.receipt-items {
  border-top: 1px solid #e2e8f0;
  border-bottom: 1px solid #e2e8f0;
  padding: 12px 0;
  margin-bottom: 12px;
}

.receipt-item-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 8px;
}

.item-desc .small {
  font-size: 0.75rem;
}

.receipt-total {
  display: flex;
  justify-content: space-between;
  font-size: 1.1rem;
  font-weight: 700;
  color: #1a202c;
  margin-bottom: 4px;
}

.btn-close-modal {
  width: 100%;
  background: #1a202c;
  color: white;
  font-weight: 700;
  padding: 14px;
  border-radius: 12px;
  border: none;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-close-modal:hover {
  background: #2d3748;
}

/* Animations */
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pop {
  0% { transform: scale(0.9); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
