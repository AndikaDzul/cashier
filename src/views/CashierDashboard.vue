<template>
  <div class="cashier-layout">
    <!-- SIDEBAR -->
    <aside class="sidebar">
      <div class="sidebar-header">
        <h3 class="brand">
          <i class="fas fa-cash-register me-2"></i> Kasir<span class="text-primary">App</span>
        </h3>
      </div>

      <ul class="menu">
        <li @click="goPage('dashboard')" :class="{ active: page === 'dashboard' }">
          <div class="icon-wrapper"><i class="fas fa-home"></i></div>
          <span>Dashboard</span>
        </li>
        <li @click="goPage('orders')" :class="{ active: page === 'orders' }">
          <div class="icon-wrapper"><i class="fas fa-receipt"></i></div>
          <span>Pesanan</span>
        </li>
        <li @click="goPage('foods')" :class="{ active: page === 'foods' }">
          <div class="icon-wrapper"><i class="fas fa-utensils"></i></div>
          <span>Menu Makanan</span>
        </li>
        <li @click="goPage('reports')" :class="{ active: page === 'reports' }">
          <div class="icon-wrapper"><i class="fas fa-chart-line"></i></div>
          <span>Laporan</span>
        </li>
        <li @click="logout" class="logout-item">
          <div class="icon-wrapper"><i class="fas fa-sign-out-alt"></i></div>
          <span>Logout</span>
        </li>
      </ul>
    </aside>

    <!-- MAIN CONTENT -->
    <main class="content">
      <!-- HEADER -->
      <header class="topbar">
        <div class="d-flex justify-content-between align-items-center h-100 px-4">
          <div>
            <h2 class="page-title">{{ pageTitle }}</h2>
            <p class="text-muted small m-0">{{ new Date().toLocaleDateString('id-ID', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' }) }}</p>
          </div>
          
          <div class="user-info">
            <div class="text-end me-3 d-none d-md-block">
              <small class="text-muted d-block">Selamat Bekerja,</small>
              <span class="fw-bold text-dark">{{ cashierName }}</span>
            </div>
            <img src="https://ui-avatars.com/api/?name=Kasir&background=4e73df&color=fff" class="user-avatar shadow-sm" />
          </div>
        </div>
      </header>

      <!-- LOADING -->
      <div v-if="loading" class="loading-overlay">
        <div class="spinner-border text-primary" role="status" style="width: 3rem; height: 3rem;">
          <span class="visually-hidden">Loading...</span>
        </div>
      </div>

      <div class="content-body">
        <!-- DASHBOARD -->
        <div v-if="page === 'dashboard' && !loading" class="dashboard fade-in">
          <div class="row g-4">
            <div class="col-md-4">
              <div class="stat-card blue-gradient">
                <div class="stat-content">
                  <h6>Penghasilan Hari Ini</h6>
                  <h3>{{ formatRupiah(omzet) }}</h3>
                </div>
                <div class="stat-icon">
                  <i class="fas fa-wallet"></i>
                </div>
              </div>
            </div>
            <div class="col-md-4">
              <div class="stat-card green-gradient">
                <div class="stat-content">
                  <h6>Total Transaksi</h6>
                  <h3>{{ totalTransaksi }}</h3>
                </div>
                <div class="stat-icon">
                  <i class="fas fa-receipt"></i>
                </div>
              </div>
            </div>
            <div class="col-md-4">
              <div class="stat-card orange-gradient">
                <div class="stat-content">
                  <h6>Pelanggan Hari Ini</h6>
                  <h3>{{ pelangganHariIni }}</h3>
                </div>
                <div class="stat-icon">
                  <i class="fas fa-users"></i>
                </div>
              </div>
            </div>
          </div>

          <div class="card mt-4 border-0 shadow-sm rounded-4 overflow-hidden">
            <div class="card-header bg-white py-3 border-0">
              <h5 class="fw-bold m-0 text-dark"><i class="fas fa-chart-area me-2 text-primary"></i>Grafik Penjualan Mingguan</h5>
            </div>
            <div class="card-body">
              <div style="height: 300px;">
                <canvas id="salesChart"></canvas>
              </div>
            </div>
          </div>
        </div>

        <!-- PESANAN -->
        <div v-if="page === 'orders' && !loading" class="orders-page fade-in">
          <div class="d-flex justify-content-between align-items-center mb-4">
            <h3 class="fw-bold text-dark m-0">📦 Pesanan Terbaru</h3>
            <span class="badge bg-primary rounded-pill px-3 py-2">{{ latestOrders.length }} Pesanan</span>
          </div>

          <div v-if="latestOrders.length === 0" class="empty-state text-center py-5">
            <i class="fas fa-box-open fa-4x text-muted mb-3"></i>
            <h5 class="text-muted">Belum ada pesanan masuk hari ini.</h5>
          </div>

          <div v-else class="table-responsive rounded-4 shadow-sm bg-white">
            <table class="table table-hover align-middle mb-0 custom-table">
              <thead class="bg-light">
                <tr>
                  <th class="ps-4">No</th>
                  <th>Pelanggan</th>
                  <th>Email</th>
                  <th>Meja</th>
                  <th>Menu</th>
                  <th>Total</th>
                  <th>Metode</th>
                  <th>Status</th>
                  <th class="text-end pe-4">Aksi</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(order, index) in latestOrders" :key="order._id || index">
                  <td class="ps-4 fw-bold text-muted">{{ index + 1 }}</td>
                  <td>
                    <div class="fw-bold text-dark">{{ order.customerName || order.user?.name || 'Umum' }}</div>
                  </td>
                  <td class="text-muted small">{{ order.customerEmail || order.email || order.user?.email || '-' }}</td>
                  <td>
                    <span class="badge bg-light text-dark border" v-if="order.items && order.items.length">
                      {{ order.items.map(i => i.noMeja || '-').join(', ') }}
                    </span>
                    <span v-else>-</span>
                  </td>
                  <td>
                    <div class="d-flex flex-column">
                      <span v-for="item in order.items" :key="item.id" class="small text-dark">
                        {{ item.nama }} <span class="text-muted">x{{ item.jumlah }}</span>
                      </span>
                    </div>
                  </td>
                  <td class="fw-bold text-primary">{{ formatRupiah(order.amount || order.total) }}</td>
                  <td><span class="badge bg-info text-dark bg-opacity-10">{{ order.metodePembayaran || 'Cash' }}</span></td>
                  <td>
                    <span
                      class="badge rounded-pill"
                      :class="order.status === 'done' ? 'bg-success bg-opacity-10 text-success' : 'bg-warning bg-opacity-10 text-warning'"
                    >
                      {{ order.status === 'done' ? 'Selesai' : 'Menunggu' }}
                    </span>
                  </td>
                  <td class="text-end pe-4">
                    <button
                      v-if="order.status !== 'done'"
                      class="btn btn-sm btn-success me-2 rounded-pill px-3"
                      @click="setOrderDone(order)"
                    >
                      <i class="fas fa-check me-1"></i> Selesai
                    </button>
                    <button class="btn btn-sm btn-outline-danger rounded-circle" @click="deleteOrder(order._id)" title="Hapus">
                      <i class="fas fa-trash"></i>
                    </button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- MENU MAKANAN -->
        <div v-if="page === 'foods' && !loading" class="foods-page fade-in">
          <div class="d-flex justify-content-between align-items-center mb-4">
            <div>
              <h3 class="fw-bold text-dark m-0">🍔 Menu Makanan</h3>
              <p class="text-muted small m-0">Kelola daftar menu restoran</p>
            </div>
            <button class="btn btn-primary rounded-pill px-4 shadow-sm" @click="openAddModal">
              <i class="fas fa-plus me-2"></i> Tambah Menu
            </button>
          </div>

          <!-- Input Search -->
          <div class="search-bar mb-4 position-relative">
            <i class="fas fa-search search-icon text-muted"></i>
            <input
              v-model="searchKeyword"
              @input="searchFoods"
              type="text"
              class="form-control form-control-lg ps-5 rounded-pill border-0 shadow-sm"
              placeholder="Cari menu makanan..."
            />
          </div>

          <div v-if="filteredFoods.length === 0" class="empty-state text-center py-5">
             <i class="fas fa-hamburger fa-4x text-muted mb-3"></i>
             <h5 class="text-muted">Menu tidak ditemukan.</h5>
          </div>

          <div v-else class="row g-4">
            <div v-for="food in filteredFoods" :key="food._id" class="col-md-4 col-lg-3">
              <div class="card food-card h-100 border-0 shadow-sm">
                <div class="food-img-wrapper">
                  <img
                    :src="food.image || 'https://via.placeholder.com/300?text=No+Image'"
                    class="card-img-top food-img"
                  />
                  <span class="category-badge">{{ food.kategori || "Umum" }}</span>
                </div>
                <div class="card-body d-flex flex-column">
                  <h5 class="fw-bold text-dark mb-1">{{ food.nama || 'Menu tanpa nama' }}</h5>
                  <p class="text-muted small flex-grow-1">{{ food.keterangan || "Tidak ada keterangan" }}</p>
                  <div class="d-flex justify-content-between align-items-end mt-3">
                    <h5 class="text-primary fw-bold m-0">{{ formatRupiah(food.harga || 0) }}</h5>
                    <div class="action-buttons">
                      <button class="btn btn-sm btn-light text-warning me-1 rounded-circle" @click="openEditModal(food)">
                        <i class="fas fa-pen"></i>
                      </button>
                      <button class="btn btn-sm btn-light text-danger rounded-circle" @click="deleteFood(food._id)">
                        <i class="fas fa-trash"></i>
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- MODAL TAMBAH / EDIT -->
          <div v-if="showModal" class="modal-backdrop-custom">
            <div class="modal-content-custom shadow-lg">
              <div class="modal-header border-bottom pb-3 mb-3 d-flex justify-content-between align-items-center">
                <h4 class="fw-bold m-0">{{ editMode ? 'Edit Menu' : 'Tambah Menu Baru' }}</h4>
                <button class="btn-close" @click="closeModal"></button>
              </div>

              <div class="modal-body">
                <div class="mb-3">
                  <label class="form-label fw-bold small text-muted">Nama Menu</label>
                  <input v-model="form.nama" class="form-control" placeholder="Contoh: Nasi Goreng" />
                </div>

                <div class="row">
                  <div class="col-md-6 mb-3">
                    <label class="form-label fw-bold small text-muted">Harga (Rp)</label>
                    <input v-model="form.harga" type="number" class="form-control" placeholder="0" />
                  </div>
                  <div class="col-md-6 mb-3">
                    <label class="form-label fw-bold small text-muted">Kategori</label>
                    <input v-model="form.kategori" class="form-control" placeholder="Contoh: Makanan" />
                  </div>
                </div>

                <div class="mb-3">
                  <label class="form-label fw-bold small text-muted">Keterangan</label>
                  <textarea v-model="form.keterangan" class="form-control" rows="2" placeholder="Deskripsi singkat..."></textarea>
                </div>

                <div class="mb-3">
                  <label class="form-label fw-bold small text-muted">URL Gambar</label>
                  <input v-model="form.image" class="form-control" placeholder="https://..." />
                </div>
              </div>

              <div class="modal-footer pt-3 border-top d-flex justify-content-end gap-2">
                <button class="btn btn-light rounded-pill px-4" @click="closeModal">Batal</button>
                <button class="btn btn-primary rounded-pill px-4" @click="saveFood">
                  <i class="fas fa-save me-2"></i> Simpan
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- LAPORAN -->
        <div v-if="page === 'reports' && !loading" class="reports-page fade-in">
          <div class="row mb-4">
            <div class="col-md-4">
              <div class="stat-card green-gradient">
                <div class="stat-content">
                  <h6>Total Semua Penjualan</h6>
                  <h3>{{ formatRupiah(totalPenjualan) }}</h3>
                </div>
                <div class="stat-icon">
                  <i class="fas fa-money-bill-wave"></i>
                </div>
              </div>
            </div>
          </div>

          <div class="card p-4 shadow-sm mb-4 border-0 rounded-4">
            <h5 class="fw-bold mb-3 text-dark">📊 Grafik Penjualan (Per Hari)</h5>
            <div style="height: 300px;">
              <canvas id="salesReportChart"></canvas>
            </div>
          </div>

          <div class="card p-4 shadow-sm border-0 rounded-4">
            <h5 class="fw-bold mb-4 text-dark">🧾 Riwayat Transaksi</h5>

            <div v-if="salesReport.length === 0" class="alert alert-info border-0 bg-info bg-opacity-10 text-info">
              <i class="fas fa-info-circle me-2"></i> Belum ada riwayat transaksi.
            </div>

            <div class="transaction-list">
              <div
                v-for="order in salesReport"
                :key="order._id"
                class="transaction-item p-3 mb-3 bg-light rounded-3 d-flex flex-column flex-md-row justify-content-between align-items-md-center"
              >
                <div class="d-flex align-items-center mb-2 mb-md-0">
                  <div class="icon-circle bg-white text-primary shadow-sm me-3">
                    <i class="fas fa-receipt"></i>
                  </div>
                  <div>
                    <h6 class="fw-bold m-0 text-dark">{{ order.customerName || order.user?.name || 'Pelanggan Umum' }}</h6>
                    <small class="text-muted">{{ order.tanggal }} &bull; {{ order.metodePembayaran }}</small>
                  </div>
                </div>

                <div class="d-flex align-items-center gap-4">
                  <div class="text-end">
                    <small class="text-muted d-block">Total</small>
                    <span class="fw-bold text-success">{{ formatRupiah(order.amount) }}</span>
                  </div>
                  <button
                    class="btn btn-sm btn-outline-danger rounded-circle"
                    @click="deleteOrder(order._id)"
                    title="Hapus Riwayat"
                  >
                    <i class="fas fa-trash"></i>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- RECEIPT MODAL -->
    <div v-if="showReceipt" class="receipt-modal">
      <div class="receipt-wrapper fade-in-up">
        <div class="receipt-box shadow-lg" id="printArea">
          <!-- Header -->
          <div class="receipt-header text-center mb-3">
            <h3 class="fw-bold mb-1">Karts Foods</h3>
            <p class="small text-muted m-0">Komplek Spenda</p>
            <p class="small text-muted m-0">Telp: 0813-222-33928</p>
          </div>

          <div class="dashed-line mb-3"></div>

          <!-- Info transaksi -->
          <div class="receipt-info small mb-3">
            <div class="d-flex justify-content-between mb-1">
              <span class="text-muted">No. Transaksi</span>
              <span class="fw-bold">{{ receiptData.txnId }}</span>
            </div>
            <div class="d-flex justify-content-between mb-1">
              <span class="text-muted">Kasir</span>
              <span>{{ cashierName }}</span>
            </div>
            <div class="d-flex justify-content-between mb-1">
              <span class="text-muted">Email</span>
              <span>{{ receiptData.customerEmail || '-' }}</span>
            </div>
            <div class="d-flex justify-content-between">
              <span class="text-muted">Waktu</span>
              <span>{{ formatDate(receiptData.createdAt) }}</span>
            </div>
          </div>

          <div class="dashed-line mb-3"></div>

          <!-- Items -->
          <div class="receipt-items mb-3">
            <div v-for="(item, idx) in receiptData.items" :key="idx" class="receipt-item small mb-2">
              <div class="d-flex justify-content-between">
                <div>
                  <div class="fw-bold">{{ item.nama }}</div>
                  <div class="text-muted x-small" v-if="item.keterangan">{{ item.keterangan }}</div>
                </div>
                <div class="text-end">
                  <div>{{ item.jumlah }} x {{ formatRupiah(item.harga) }}</div>
                  <div class="fw-bold">{{ formatRupiah((item.harga || 0) * (item.jumlah || 0)) }}</div>
                </div>
              </div>
            </div>
          </div>

          <div class="dashed-line mb-3"></div>

          <!-- Totals -->
          <div class="receipt-totals small">
            <div class="d-flex justify-content-between mb-1">
              <span>Subtotal</span>
              <span>{{ formatRupiah(receiptData.subtotal || receiptData.amount || 0) }}</span>
            </div>
            <div v-if="receiptData.tax" class="d-flex justify-content-between mb-1">
              <span>Pajak</span>
              <span>{{ formatRupiah(receiptData.tax) }}</span>
            </div>
            <div class="d-flex justify-content-between fw-bold fs-6 mt-2">
              <span>TOTAL</span>
              <span>{{ formatRupiah(receiptData.amount || 0) }}</span>
            </div>

            <div v-if="receiptData.payment" class="d-flex justify-content-between mt-2 text-muted">
              <span>Bayar</span>
              <span>{{ formatRupiah(receiptData.payment) }}</span>
            </div>
            <div v-if="receiptData.change" class="d-flex justify-content-between text-muted">
              <span>Kembalian</span>
              <span>{{ formatRupiah(receiptData.change) }}</span>
            </div>
          </div>

          <div class="dashed-line my-3"></div>

          <div class="text-center small text-muted">
            <p class="m-0">Terima kasih telah berbelanja!</p>
            <p class="m-0 x-small">Barang yang sudah dibeli tidak dapat dikembalikan.</p>
          </div>
        </div>

        <!-- Buttons -->
        <div class="receipt-actions mt-4 d-flex justify-content-center gap-3">
          <button class="btn btn-primary rounded-pill px-4 shadow" @click="printReceipt">
            <i class="fas fa-print me-2"></i> Cetak Struk
          </button>
          <button class="btn btn-light rounded-pill px-4 shadow-sm" @click="closeReceipt">Tutup</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import Chart from "chart.js/auto";

export default {
  name: "CashierDashboard",
  data() {
    return {
      page: "dashboard",
      cashierName: "",
      omzet: 0,
      totalTransaksi: 0,
      pelangganHariIni: 0,
      latestOrders: [],
      backendUrl: "https://backend-kulineran-complited.vercel.app",
      salesReport: [],
      foods: [],
      filteredFoods: [],
      searchKeyword: "",
      showModal: false,
      editMode: false,
      form: {
        _id: null,
        nama: "",
        harga: 0,
        kategori: "",
        keterangan: "",
        image: ""
      },
      // chart instances
      dashboardChartInstance: null,
      reportChartInstance: null,

      authToken: localStorage.getItem("auth_cashier") || null,
      userInfo: JSON.parse(localStorage.getItem("auth_cashier_info") || "{}"),
      loading: true,

      // Receipt related
      showReceipt: false,
      receiptData: {
        txnId: "",
        _id: "",
        items: [],
        subtotal: 0,
        tax: 0,
        amount: 0,
        payment: 0,
        change: 0,
        createdAt: new Date().toISOString(),
        customerName: "",
        customerEmail: ""
      },
    };
  },

  computed: {
    pageTitle() {
      if (this.page === "dashboard") return "Dashboard Overview";
      if (this.page === "orders") return "Kelola Pesanan";
      if (this.page === "foods") return "Daftar Menu";
      if (this.page === "reports") return "Laporan Penjualan";
      return "Kasir App";
    },
    totalPenjualan() {
      return this.salesReport.reduce((t, o) => t + (Number(o.amount) || 0), 0);
    },
  },

  watch: {
    latestOrders: {
      handler() {
        this.refreshDashboardStats();
      },
      deep: true,
      immediate: true
    },
    searchKeyword() {
      this.searchFoods();
    },
    // jika user pindah ke dashboard, render chart (pastikan DOM ready)
    page(newPage) {
      if (newPage === "dashboard") {
        this.$nextTick(() => this.renderDashboardChart());
      } else if (newPage === "reports") {
        this.$nextTick(() => this.renderSalesReportChart());
      }
    },
    // jika data laporan berubah, update chart laporan
    salesReport: {
      handler() {
        if (this.page === "reports") {
          this.$nextTick(() => this.renderSalesReportChart());
        }
      },
      deep: true
    }
  },

  created() {
    this.cashierName = this.userInfo.name || "Kasir Karts Foods";
    this.fetchAllData();
  },

  mounted() {
    // render chart saat mounted (tapi pakai nextTick untuk memastikan canvas ada)
    this.$nextTick(() => {
      if (this.page === "dashboard") this.renderDashboardChart();
    });
  },

  beforeUnmount() {
    // destroy semua chart bila ada
    if (this.dashboardChartInstance && this.dashboardChartInstance.canvas) {
      try { this.dashboardChartInstance.destroy(); } catch (e) { /* noop */ }
      this.dashboardChartInstance = null;
    }
    if (this.reportChartInstance && this.reportChartInstance.canvas) {
      try { this.reportChartInstance.destroy(); } catch (e) { /* noop */ }
      this.reportChartInstance = null;
    }
  },

  methods: {
    async fetchAllData() {
      this.loading = true;
      await Promise.all([this.fetchOrders(), this.fetchSalesReport(), this.fetchFoods()]);
      this.loading = false;
      // render chart jika halaman dashboard masih aktif
      this.$nextTick(() => {
        if (this.page === "dashboard") this.renderDashboardChart();
        if (this.page === "reports") this.renderSalesReportChart();
      });
    },

    goPage(page) {
      this.page = page;
      // rendering handled by watcher 'page'
    },

    logout() {
      localStorage.removeItem("auth_cashier");
      localStorage.removeItem("auth_cashier_info");
      this.$router.replace("/login-cashier");
    },

    async fetchOrders() {
      try {
        const res = await fetch(`${this.backendUrl}/orders`, {
          headers: { Authorization: `Bearer ${this.authToken}` }
        });
        const data = await res.json();
        this.latestOrders = Array.isArray(data) ? data.reverse().map(o => ({
          ...o,
          status: o.status || "pending",
          createdAt: o.createdAt || new Date().toISOString()
        })) : [];
      } catch (err) { console.error(err); this.latestOrders = []; }
      console.log("Fetched orders:", this.latestOrders); // DEBUG: Check if email exists in orders
    },

    async fetchSalesReport() {
      try {
        const res = await fetch(`${this.backendUrl}/orders`, {
          headers: { Authorization: `Bearer ${this.authToken}` }
        });
        const data = await res.json();
        this.salesReport = Array.isArray(data) ? data.reverse().map(o => ({
          ...o,
          amount: Number(o.amount || 0),
          tanggal: new Date(o.createdAt).toLocaleString("id-ID"),
          createdAt: o.createdAt || new Date().toISOString()
        })) : [];
      } catch (err) { console.error(err); this.salesReport = []; }
    },

    async fetchFoods() {
      try {
        const res = await fetch(`${this.backendUrl}/foods`, {
          headers: { Authorization: `Bearer ${this.authToken}` },
        });
        const data = await res.json();
        this.foods = Array.isArray(data) ? data : [];
        this.filteredFoods = this.foods;
      } catch (err) { 
        console.error(err); 
        this.foods = [];
        this.filteredFoods = [];
      }
    },

    searchFoods() {
      const keyword = this.searchKeyword.trim().toLowerCase();
      this.filteredFoods = this.foods.filter(f => (f.nama || "").toLowerCase().includes(keyword));
    },

    refreshDashboardStats() {
      this.totalTransaksi = this.latestOrders.length;
      
      // Get today's date in local time (YYYY-MM-DD)
      const d = new Date();
      const today = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;

      // Filter orders for today
      const todayOrders = this.latestOrders.filter(o => {
        if (!o.createdAt) return false;
        const orderDate = new Date(o.createdAt);
        const dateStr = `${orderDate.getFullYear()}-${String(orderDate.getMonth() + 1).padStart(2, '0')}-${String(orderDate.getDate()).padStart(2, '0')}`;
        return dateStr === today;
      });

      // Sum amount of TODAY'S orders (include pending to show potential income)
      this.omzet = todayOrders.reduce((sum, o) => sum + Number(o.amount || 0), 0);

      // Count customers today
      const customersToday = todayOrders.map(o => o.customerName || o.user?.name || "Tidak Diketahui");
      this.pelangganHariIni = [...new Set(customersToday)].length;
    },

    // ----- SET ORDER DONE + SHOW RECEIPT -----
    async setOrderDone(order) {
      try {
        order.status = "done";
        await fetch(`${this.backendUrl}/orders/${order._id}`, {
          method: "PATCH",
          headers: {
            "Content-Type": "application/json",
            Authorization: `Bearer ${this.authToken}`
          },
          body: JSON.stringify({ status: "done" }),
        });

        this.refreshDashboardStats();

        const txnId = this.generateTxnId(order._id);
        const createdAt = order.createdAt || new Date().toISOString();
        const items = Array.isArray(order.items) ? order.items : [];

        const subtotal = items.reduce((s, it) => s + ((Number(it.harga) || 0) * (Number(it.jumlah) || 0)), 0);
        const tax = order.tax ? Number(order.tax) : 0;
        const amount = Number(order.amount || subtotal + tax);
        const payment = order.payment ? Number(order.payment) : amount;
        const change = payment - amount;

        this.receiptData = {
          txnId,
          _id: order._id,
          items,
          subtotal,
          tax,
          amount,
          payment,
          change,
          createdAt,
          customerName: order.customerName || "",
          customerEmail: order.customerEmail || order.email || order.user?.email || ""
        };

        this.showReceipt = true;
      } catch (err) {
        console.error("Gagal set order done:", err);
        alert("Terjadi error saat menandai pesanan selesai.");
      }
    },

    generateTxnId(orderId) {
      const d = new Date();
      const pad = n => String(n).padStart(2, "0");
      const datePart = `${d.getFullYear()}${pad(d.getMonth()+1)}${pad(d.getDate())}`;
      const timePart = `${pad(d.getHours())}${pad(d.getMinutes())}`;
      const suffix = orderId ? String(orderId).slice(-4) : Math.floor(Math.random()*9000)+1000;
      return `KF-${datePart}-${timePart}-${suffix}`;
    },

    async deleteOrder(id) {
      if (!confirm("Yakin ingin menghapus pesanan ini?")) return;
      await fetch(`${this.backendUrl}/orders/${id}`, {
        method: "DELETE",
        headers: { Authorization: `Bearer ${this.authToken}` }
      });
      this.latestOrders = this.latestOrders.filter(o => o._id !== id);
      this.salesReport = this.salesReport.filter(o => o._id !== id);
      this.refreshDashboardStats();
    },

    openAddModal() {
      this.editMode = false;
      this.form = { nama: "", harga: 0, kategori: "", keterangan: "", image: "" };
      this.showModal = true;
    },

    openEditModal(food) {
      this.editMode = true;
      this.form = { ...food };
      this.showModal = true;
    },

    closeModal() {
      this.showModal = false;
    },

    async saveFood() {
      if (!this.form.nama || !this.form.harga) {
        alert("Nama & harga wajib diisi!");
        return;
      }

      const method = this.editMode ? "PATCH" : "POST";
      const url = this.editMode
        ? `${this.backendUrl}/foods/${this.form._id}`
        : `${this.backendUrl}/foods`;

      await fetch(url, {
        method,
        headers: {
          "Content-Type": "application/json",
          Authorization: `Bearer ${this.authToken}`,
        },
        body: JSON.stringify(this.form),
      });

      this.showModal = false;
      this.fetchFoods();
    },

    async deleteFood(id) {
      if (!confirm("Hapus menu ini?")) return;
      await fetch(`${this.backendUrl}/foods/${id}`, {
        method: "DELETE",
        headers: { Authorization: `Bearer ${this.authToken}` },
      });
      this.fetchFoods();
    },

    // --- Chart: Dashboard (Weekly sales) ---
    async renderDashboardChart() {
      // pastikan canvas ada di DOM
      await this.$nextTick();

      // hanya render bila halaman dashboard aktif
      if (this.page !== "dashboard") return;

      const canvas = document.getElementById("salesChart");
      if (!canvas) {
        // canvas belum ada di DOM (mis: tampilannya belum render) -> abort
        return;
      }

      // jika ada chart sebelumnya, destroy hanya jika canvas masih ada
      if (this.dashboardChartInstance) {
        try {
          if (this.dashboardChartInstance.canvas) this.dashboardChartInstance.destroy();
        } catch (e) { /* ignore destroy error */ }
        this.dashboardChartInstance = null;
      }

      // Buat chart baru (gunakan elemen canvas langsung)
      try {
        this.dashboardChartInstance = new Chart(canvas, {
          type: "line",
          data: {
            labels: ["Sen", "Sel", "Rab", "Kam", "Jum", "Sab", "Min"],
            datasets: [
              {
                label: "Penjualan",
                data: [120, 150, 180, 220, 200, 250, 190],
                tension: 0.4,
                borderWidth: 3,
                borderColor: '#4e73df',
                pointBackgroundColor: '#fff',
                pointBorderColor: '#4e73df',
                pointRadius: 5,
                fill: true,
                backgroundColor: 'rgba(78, 115, 223, 0.05)'
              },
            ],
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { display: false }
            },
            scales: {
              y: { 
                beginAtZero: true,
                grid: { borderDash: [2, 4], color: '#f0f0f0' },
                ticks: { font: { family: 'Poppins' } }
              },
              x: {
                grid: { display: false },
                ticks: { font: { family: 'Poppins' } }
              }
            }
          }
        });
      } catch (err) {
        console.error("Gagal render dashboard chart:", err);
      }
    },

    // --- Chart: Sales report (per day) ---
    async renderSalesReportChart() {
      await this.$nextTick();

      if (this.page !== "reports") return;

      // destroy existing safely
      if (this.reportChartInstance) {
        try {
          if (this.reportChartInstance.canvas) this.reportChartInstance.destroy();
        } catch (e) { /* noop */ }
        this.reportChartInstance = null;
      }

      const grouped = {};
      this.salesReport.forEach(o => {
        const d = new Date(o.createdAt).toLocaleDateString("id-ID");
        grouped[d] = (grouped[d] || 0) + (Number(o.amount) || 0);
      });

      const canvas = document.getElementById("salesReportChart");
      if (!canvas) return;

      try {
        // gunakan context untuk fleksibilitas
        const ctx = canvas.getContext("2d");
        this.reportChartInstance = new Chart(ctx, {
          type: "bar",
          data: {
            labels: Object.keys(grouped),
            datasets: [
              {
                type: "line",
                label: "Tren Penjualan",
                data: Object.values(grouped),
                borderWidth: 3,
                borderColor: '#1cc88a',
                tension: 0.4,
                fill: false,
              },
              {
                type: "bar",
                label: "Total Penjualan",
                data: Object.values(grouped),
                backgroundColor: 'rgba(28, 200, 138, 0.6)',
                borderRadius: 4,
                borderWidth: 0,
              },
            ],
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
              legend: { position: 'top' }
            },
            scales: { 
              y: { 
                beginAtZero: true,
                grid: { borderDash: [2, 4], color: '#f0f0f0' }
              },
              x: {
                grid: { display: false }
              }
            }
          }
        });
      } catch (err) {
        console.error("Gagal render sales report chart:", err);
      }
    },

    /* ----------------------- PRINT / RECEIPT ----------------------- */
    printReceipt() {
      const printArea = document.getElementById("printArea");
      if (!printArea) return alert("Area cetak tidak ditemukan.");
      const printContents = printArea.outerHTML;
      const styles = `
        <style>
          body { font-family: 'Courier New', monospace; padding: 20px; color: #000; }
          .receipt-box { width: 100%; max-width: 320px; margin: 0 auto; border: 1px solid #eee; padding: 15px; }
          .receipt-header h3 { margin: 0 0 5px; font-size: 18px; font-weight: bold; text-align: center; }
          .receipt-header p { margin: 0; font-size: 12px; text-align: center; }
          .dashed-line { border-top: 1px dashed #000; margin: 10px 0; }
          .small { font-size: 12px; }
          .d-flex { display: flex; justify-content: space-between; }
          .fw-bold { font-weight: bold; }
          .text-end { text-align: right; }
          .mb-1 { margin-bottom: 4px; }
          .text-center { text-align: center; }
        </style>
      `;
      const w = window.open("", "_blank", "width=400,height=600");
      w.document.write(`<html><head><title>Struk Karts Foods</title>${styles}</head><body>${printContents}</body></html>`);
      w.document.close();
      w.focus();
      setTimeout(() => {
        w.print();
        w.close();
      }, 500);
    },

    closeReceipt() {
      this.showReceipt = false;
    },

    formatDate(d) {
      try {
        return new Date(d).toLocaleString("id-ID");
      } catch {
        return d;
      }
    },

    formatRupiah(v) {
      return new Intl.NumberFormat("id-ID", {
        style: "currency",
        currency: "IDR",
      }).format(Number(v) || 0);
    }
  }
};
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

/* Global & Layout */
.cashier-layout {
  display: flex;
  height: 100vh;
  background-color: #f3f4f8;
  font-family: 'Poppins', sans-serif;
  overflow: hidden;
}

/* Sidebar */
.sidebar {
  width: 280px;
  background: #1e1e2d;
  color: #a2a3b7;
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
  z-index: 100;
  box-shadow: 4px 0 20px rgba(0,0,0,0.1);
}

.sidebar-header {
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-bottom: 1px solid rgba(255,255,255,0.05);
}

.brand {
  font-size: 24px;
  font-weight: 700;
  color: #fff;
  letter-spacing: 1px;
  margin: 0;
}

.menu {
  list-style: none;
  padding: 20px 15px;
  margin: 0;
  flex: 1;
}

.menu li {
  padding: 12px 20px;
  margin-bottom: 8px;
  border-radius: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 15px;
  transition: all 0.3s ease;
  font-weight: 500;
}

.menu li:hover {
  background: rgba(255,255,255,0.05);
  color: #fff;
}

.menu li.active {
  background: linear-gradient(90deg, #4e73df 0%, #224abe 100%);
  color: #fff;
  box-shadow: 0 5px 15px rgba(78, 115, 223, 0.3);
}

.icon-wrapper {
  width: 30px;
  text-align: center;
  font-size: 18px;
}

.logout-item {
  margin-top: auto;
  color: #ff6b6b;
}
.logout-item:hover {
  background: rgba(255, 107, 107, 0.1) !important;
  color: #ff4757 !important;
}

/* Content Area */
.content {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  position: relative;
}

/* Topbar */
.topbar {
  height: 80px;
  background: #fff;
  box-shadow: 0 2px 10px rgba(0,0,0,0.02);
  z-index: 10;
}

.page-title {
  font-size: 22px;
  font-weight: 700;
  color: #1e1e2d;
  margin: 0;
}

.user-avatar {
  width: 45px;
  height: 45px;
  border-radius: 50%;
  border: 2px solid #fff;
  cursor: pointer;
}

/* Body Content */
.content-body {
  flex: 1;
  overflow-y: auto;
  padding: 30px;
}

/* Cards & Stats */
.stat-card {
  background: #fff;
  border-radius: 20px;
  padding: 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 10px 30px rgba(0,0,0,0.03);
  transition: transform 0.3s ease;
  position: relative;
  overflow: hidden;
}

.stat-card:hover {
  transform: translateY(-5px);
}

.stat-content h6 {
  color: #888;
  font-size: 14px;
  margin-bottom: 8px;
  font-weight: 500;
}

.stat-content h3 {
  font-size: 24px;
  font-weight: 700;
  color: #2d3436;
  margin: 0;
}

.stat-icon {
  width: 60px;
  height: 60px;
  border-radius: 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
}

.blue-gradient .stat-icon { background: rgba(78, 115, 223, 0.1); color: #4e73df; }
.green-gradient .stat-icon { background: rgba(28, 200, 138, 0.1); color: #1cc88a; }
.orange-gradient .stat-icon { background: rgba(246, 194, 62, 0.1); color: #f6c23e; }

/* Tables */
.custom-table thead th {
  border: none;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #888;
  padding: 15px 10px;
  font-weight: 600;
}

.custom-table tbody tr {
  transition: background 0.2s;
}

.custom-table tbody tr:hover {
  background-color: #f8f9fc;
}

.custom-table td {
  border-bottom: 1px solid #f0f0f0;
  padding: 15px 10px;
  font-size: 14px;
}

/* Food Cards */
.food-card {
  transition: all 0.3s ease;
  border-radius: 16px;
  overflow: hidden;
}

.food-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 30px rgba(0,0,0,0.08) !important;
}

.food-img-wrapper {
  position: relative;
  height: 180px;
}

.food-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.category-badge {
  position: absolute;
  top: 15px;
  right: 15px;
  background: rgba(0,0,0,0.6);
  color: #fff;
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 11px;
  backdrop-filter: blur(4px);
}

/* Modals */
.modal-backdrop-custom {
  position: fixed; top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.5);
  backdrop-filter: blur(5px);
  display: flex; align-items: center; justify-content: center;
  z-index: 1050;
}

.modal-content-custom {
  background: #fff;
  width: 500px;
  border-radius: 20px;
  padding: 30px;
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

/* Receipt Modal */
.receipt-modal {
  position: fixed; top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(8px);
  display: flex; align-items: center; justify-content: center;
  z-index: 2000;
}

.receipt-wrapper {
  width: 100%;
  max-width: 360px;
}

.receipt-box {
  background: #fff;
  padding: 25px;
  border-radius: 15px;
  position: relative;
}

.receipt-box::before {
  content: '';
  position: absolute;
  top: -5px; left: 10px; right: 10px;
  height: 10px;
  background: #fff;
  border-radius: 5px 5px 0 0;
  opacity: 0.5;
  z-index: -1;
}

.dashed-line {
  border-top: 2px dashed #e0e0e0;
  margin: 15px 0;
}

.x-small { font-size: 10px; }

/* Animations */
.fade-in { animation: fadeIn 0.5s ease; }
.fade-in-up { animation: fadeInUp 0.5s ease; }

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

/* Loading */
.loading-overlay {
  position: fixed; top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(255,255,255,0.8);
  display: flex; align-items: center; justify-content: center;
  z-index: 2000;
}
</style>
