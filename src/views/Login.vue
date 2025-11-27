<template>
  <div class="login-page">
    <div class="login-card animate-fade-up">
      <div class="brand-logo mb-4">
        <i class="fas fa-utensils text-primary"></i>
      </div>
      <h3 class="fw-bold text-dark mb-1">Selamat Datang</h3>
      <p class="text-muted mb-4">Silakan login untuk melanjutkan</p>

      <form @submit.prevent="handleLogin">
        <div class="form-group mb-3">
          <label class="form-label small fw-bold text-muted">Email Address</label>
          <div class="input-group">
            <span class="input-group-text bg-white border-end-0"><i class="fas fa-envelope text-muted"></i></span>
            <input 
              v-model="email" 
              type="email" 
              class="form-control border-start-0 ps-0" 
              placeholder="name@example.com" 
              required
            />
          </div>
        </div>

        <div class="form-group mb-4">
          <label class="form-label small fw-bold text-muted">Password</label>
          <div class="input-group">
            <span class="input-group-text bg-white border-end-0"><i class="fas fa-lock text-muted"></i></span>
            <input 
              v-model="password" 
              type="password" 
              class="form-control border-start-0 ps-0" 
              placeholder="••••••••" 
              required
            />
          </div>
        </div>

        <button type="submit" class="btn btn-primary w-100 rounded-pill py-3 fw-bold shadow-sm hover-lift">
          Login
        </button>
      </form>
    </div>

    <!-- PIN Modal -->
    <div v-if="showPinModal" class="modal-backdrop-custom">
      <div class="modal-content-custom pin-modal animate-pop">
        <div class="text-center mb-4">
          <div class="icon-lock mb-3">
            <i class="fas fa-lock"></i>
          </div>
          <h4 class="fw-bold">Masukkan PIN Kasir</h4>
          <p class="text-muted small">Akses terbatas untuk kasir</p>
        </div>

        <div class="d-flex justify-content-center gap-2 mb-4">
          <input 
            v-for="(digit, index) in 6" 
            :key="index"
            type="password" 
            class="pin-input" 
            maxlength="1"
            v-model="pinDigits[index]"
            ref="pinInputs"
            @input="handlePinInput(index)"
            @keydown.delete="handlePinDelete(index)"
          />
        </div>

        <div class="text-center">
          <button class="btn btn-link text-muted text-decoration-none" @click="closePinModal">Batal</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "LoginPage",
  data() {
    return {
      email: "",
      password: "",
      showPinModal: false,
      pinDigits: ["", "", "", "", "", ""],
      targetRoute: "/cashier-dashboard"
    };
  },
  methods: {
    handleLogin() {
      // Simulate Login Validation
      // For demo purposes, we accept any email/password to trigger the PIN check
      // In a real app, you would validate credentials with the backend first
      if (this.email && this.password) {
        // Show PIN Modal before redirecting
        this.showPinModal = true;
        this.$nextTick(() => {
          this.$refs.pinInputs[0].focus();
        });
      } else {
        alert("Mohon isi email dan password!");
      }
    },

    handlePinInput(index) {
      if (this.pinDigits[index].length === 1) {
        if (index < 5) {
          this.$refs.pinInputs[index + 1].focus();
        } else {
          this.verifyPin();
        }
      }
    },

    handlePinDelete(index) {
      if (this.pinDigits[index] === "" && index > 0) {
        this.$refs.pinInputs[index - 1].focus();
      }
    },

    verifyPin() {
      const pin = this.pinDigits.join("");
      if (pin === "131207") {
        // Success
        localStorage.setItem("user", JSON.stringify({ name: "Kasir", email: this.email, role: "cashier" }));
        this.$router.push(this.targetRoute);
      } else {
        alert("PIN Salah!");
        this.pinDigits = ["", "", "", "", "", ""];
        this.$refs.pinInputs[0].focus();
      }
    },

    closePinModal() {
      this.showPinModal = false;
      this.pinDigits = ["", "", "", "", "", ""];
    }
  }
};
</script>

<style scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  font-family: 'Poppins', sans-serif;
}

.login-card {
  background: white;
  padding: 40px;
  border-radius: 24px;
  width: 100%;
  max-width: 400px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.1);
  text-align: center;
}

.brand-logo {
  width: 60px;
  height: 60px;
  background: #ebf8ff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  margin: 0 auto;
}

.form-control {
  border: 1px solid #e2e8f0;
  padding: 12px;
}

.form-control:focus {
  box-shadow: none;
  border-color: #48bb78;
}

.input-group-text {
  border: 1px solid #e2e8f0;
}

.hover-lift {
  transition: transform 0.2s, box-shadow 0.2s;
}
.hover-lift:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0,0,0,0.1);
}

/* PIN Modal */
.modal-backdrop-custom {
  position: fixed; top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.6);
  backdrop-filter: blur(5px);
  display: flex; align-items: center; justify-content: center;
  z-index: 1050;
}

.pin-modal {
  background: white;
  padding: 30px;
  border-radius: 24px;
  width: 90%;
  max-width: 380px;
}

.icon-lock {
  width: 50px; height: 50px;
  background: #fff5f5;
  color: #e53e3e;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-size: 20px;
  margin: 0 auto;
}

.pin-input {
  width: 40px; height: 50px;
  border: 2px solid #e2e8f0;
  border-radius: 8px;
  text-align: center;
  font-size: 24px;
  font-weight: bold;
  outline: none;
  transition: border-color 0.2s;
}

.pin-input:focus {
  border-color: #48bb78;
}

/* Animations */
.animate-fade-up { animation: fadeUp 0.6s ease-out; }
.animate-pop { animation: pop 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); }

@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes pop {
  0% { transform: scale(0.9); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
</style>
