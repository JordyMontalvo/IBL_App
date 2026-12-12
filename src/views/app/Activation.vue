<template>
  <App :session="session" :office_id="office_id" :title="title" :crumbs="crumbs">
    <i class="load" v-if="loading"></i>

    <div v-if="notification" class="custom-notification">
      {{ notification }}
    </div>

    <!-- Pop-up de compra confirmada -->
    <ThanksModal :show="showSuccessModal" @close="showSuccessModal = false" />

    <section v-if="!loading" class="ibl-shop">
      <div class="mobile-page-head">
        <h1>{{ title }}</h1>
        <p>Productos › {{ title }}</p>
      </div>

      <div class="shop-layout">
        <div class="shop-main">
          <div class="hero" :class="{ 'hero--membership': mode === 'membership' }">
            <div class="hero-copy">
              <h2>{{ mode === 'membership' ? 'Vende una membresía' : 'Activa tu participación' }}</h2>
              <p v-if="mode === 'activation'">
                Para comercializar las membresías de IBL y acceder al plan de compensación, debes mantener una activación vigente. Esta activación te da acceso al modelo comercial.
              </p>
              <p v-else>
                Brinda acceso a un club exclusivo y genera comisiones por cada venta.
              </p>
            </div>
            <div class="hero-points" v-if="mode === 'activation'">
              <div class="hero-point"><i class="fas fa-chart-bar"></i><span>Comercializa membresías</span></div>
              <div class="hero-point"><i class="fas fa-users"></i><span>Construye tu equipo</span></div>
              <div class="hero-point"><i class="fas fa-trophy"></i><span>Accede a comisiones y beneficios</span></div>
            </div>
            <div class="hero-points" v-else>
              <div class="hero-point"><i class="fas fa-star"></i><span>Experiencias exclusivas</span></div>
              <div class="hero-point"><i class="fas fa-users"></i><span>Más bienestar y calidad de vida</span></div>
              <div class="hero-point"><i class="fas fa-chart-line"></i><span>Oportunidad de crecimiento</span></div>
            </div>
          </div>

          <div class="panel" id="planes" v-if="mode === 'activation'">
            <div class="panel-head">
              <h3><i class="fas fa-bolt"></i> Elige tu activación</h3>
              <router-link class="history-link" to="/activations" v-if="!office_id">Historial</router-link>
            </div>

            <div class="plan-grid" v-if="visibleProducts.length">
              <article
                class="plan-card"
                v-for="prod in visibleProducts"
                :key="prod.id"
                :class="{ selected: isSelected(prod) }"
                @click="selectProduct(prod)"
              >
                <span class="best-badge" v-if="isConvenient(prod)">Más conveniente</span>
                <div class="plan-icon"><i class="fas fa-calendar-alt"></i></div>
                <p class="plan-kicker">Activación</p>
                <h4>{{ prod.name }}</h4>
                <p class="plan-blurb">{{ planBlurb(prod) }}</p>
                <p class="plan-price">S/ {{ money(prod.price) }}</p>
                <ul class="feature-list">
                  <li v-for="(item, idx) in featuresFor(prod)" :key="idx">
                    <i class="fas fa-check-circle"></i>
                    <span>{{ item }}</span>
                  </li>
                </ul>
                <button type="button" class="pick-btn">
                  <span class="pick-dot"></span>
                  Seleccionar
                </button>
              </article>
            </div>
            <p v-else class="empty-plans">No hay activaciones disponibles.</p>

            <div class="note">
              <i class="fas fa-info-circle"></i>
              <div>
                <strong>Importante:</strong>
                <ul>
                  <li>La activación te habilita para comercializar membresías y participar en el plan.</li>
                  <li>El pago de activación no genera comisión para el patrocinador.</li>
                </ul>
              </div>
            </div>
          </div>

          <template v-else>
            <div class="panel" id="planes">
              <div class="panel-head">
                <h3><span class="step-no">1</span> Selecciona la membresía</h3>
              </div>
              <div class="member-grid" v-if="visibleProducts.length">
                <article
                  class="member-card"
                  v-for="(prod, i) in visibleProducts"
                  :key="prod.id"
                  :class="{ selected: isSelected(prod) }"
                  @click="selectProduct(prod)"
                >
                  <div class="member-photo" :style="{ backgroundImage: 'url(' + cardImage(prod, i) + ')' }">
                    <span class="photo-radio"></span>
                  </div>
                  <p class="member-kicker">Membresía</p>
                  <h4>{{ shortName(prod) }}</h4>
                  <p class="member-blurb">{{ tagline(prod) }}</p>
                  <p class="member-price">S/ {{ money(prod.price) }}</p>
                  <ul class="feature-list">
                    <li v-for="(item, idx) in featuresFor(prod)" :key="idx">
                      <i class="fas fa-check-circle"></i>
                      <span>{{ item }}</span>
                    </li>
                  </ul>
                </article>
              </div>
              <p v-else class="empty-plans">No hay membresías disponibles.</p>
            </div>

            <div class="panel" id="comprador">
              <div class="panel-head">
                <h3><span class="step-no">2</span> Datos del comprador</h3>
              </div>
              <div class="buyer-grid">
                <div class="field">
                  <label>DNI <span class="req">*</span></label>
                  <input v-model="buyerData.dni" placeholder="DNI" inputmode="numeric" @input="onlyDigits('dni')" />
                </div>
                <div class="field">
                  <label>Correo</label>
                  <input v-model="buyerData.email" placeholder="Correo" />
                </div>
                <div class="field">
                  <label>Nombres y Apellidos <span class="req">*</span></label>
                  <input v-model="buyerData.name" placeholder="Nombres y Apellidos" @input="onlyLetters" />
                </div>
                <div class="field">
                  <label>Dirección</label>
                  <input v-model="buyerData.address" placeholder="Dirección" />
                </div>
                <div class="field">
                  <label>Celular <span class="req">*</span></label>
                  <input v-model="buyerData.phone" placeholder="Celular" inputmode="numeric" @input="onlyDigits('phone')" />
                </div>
              </div>
            </div>
          </template>
        </div>

        <aside class="shop-side">
          <div class="summary-card">
            <h3>{{ mode === 'membership' ? 'Resumen de venta' : 'Resumen de compra' }}</h3>

            <div class="summary-product" v-if="product">
              <div v-if="mode === 'activation'" class="cal"><i class="fas fa-calendar-alt"></i></div>
              <div
                v-else
                class="summary-thumb"
                :style="{ backgroundImage: 'url(' + cardImage(product, selectedIndex) + ')' }"
              ></div>
              <div>
                <strong>{{ mode === 'membership' ? 'MEMBRESÍA ' + shortName(product) : product.name }}</strong>
                <small v-if="mode === 'activation'">Vigencia: {{ vigenciaText(product) }}</small>
                <small v-else>Valor comercial</small>
                <div v-if="mode === 'membership'">
                  <button type="button" class="linkish" @click="scrollTo('planes')">Cambiar</button>
                </div>
              </div>
              <div class="summary-price">S/ {{ money(price) }}</div>
            </div>
            <p v-else class="empty-plans">Selecciona un producto.</p>

            <div class="total-line" v-if="mode === 'activation'">
              <span>Total a pagar</span>
              <span>S/ {{ money(remaining) }}</span>
            </div>

            <div class="buyer-preview" v-if="mode === 'membership'">
              <header>
                <h4>Datos del comprador</h4>
                <button type="button" class="linkish" @click="scrollTo('comprador')">Editar</button>
              </header>
              <p><i class="fas fa-user"></i> {{ buyerData.name || 'Nombres y Apellidos' }}</p>
              <p><i class="fas fa-id-card"></i> DNI: {{ buyerData.dni || '—' }}</p>
              <p><i class="fas fa-phone"></i> Celular: {{ buyerData.phone || '—' }}</p>
              <p><i class="fas fa-envelope"></i> Correo: {{ buyerData.email || '—' }}</p>
              <p><i class="fas fa-map-marker-alt"></i> Dirección: {{ buyerData.address || '—' }}</p>
            </div>

            <div class="pay-block">
              <div class="pay-head">
                <h4>Método de pago</h4>
              </div>

              <button
                type="button"
                class="pay-option"
                :class="{ active: check }"
                role="checkbox"
                :aria-checked="check ? 'true' : 'false'"
                @click="toggleBalance()"
              >
                <i class="fas fa-wallet method"></i>
                <span class="grow">
                  <strong>Deseo usar mi saldo</strong>
                  <small>Saldo disponible: S/ {{ money(balance) }}</small>
                  <small v-if="mode === 'activation' && unavailableBalance > 0">
                    + saldo no disponible: S/ {{ money(unavailableBalance) }}
                  </small>
                </span>
                <span class="dot box"></span>
              </button>
              <button type="button" class="pay-option" :class="{ active: payChoice === 'bank' }" :disabled="covered" :style="covered ? { opacity: 0.55, cursor: 'default' } : null" @click="setPay('bank')">
                <i class="fas fa-university method"></i>
                <span class="grow"><strong>Transferencia / Depósito bancario</strong></span>
                <span class="dot"></span>
              </button>
              <button type="button" class="pay-option" :class="{ active: payChoice === 'cash' }" :disabled="covered" :style="covered ? { opacity: 0.55, cursor: 'default' } : null" @click="setPay('cash')">
                <i class="fas fa-money-bill-wave method"></i>
                <span class="grow"><strong>Efectivo</strong></span>
                <span class="dot"></span>
              </button>

              <small v-if="check && remaining > 0 && !payChoice" class="pay-hint">
                El saldo no cubre el total. Restan S/ {{ money(remaining) }}. Elige transferencia / depósito o efectivo.
              </small>
              <small v-if="covered" class="pay-hint">
                Tu saldo cubre el total: no necesitas transferencia ni efectivo.
              </small>

              <div v-if="payChoice === 'bank'" class="pay-extra">
                <select v-if="banks.length" v-model="bank">
                  <option :value="null" disabled>Selecciona un banco</option>
                  <option v-for="b in banks" :key="b" :value="b">{{ b }}</option>
                </select>
                <input v-else v-model="bank" placeholder="Banco" />
                <input v-model="date" type="date" />
                <input v-model="voucher_number" placeholder="Número de operación / voucher" @input="onlyVoucher($event, 'voucher_number')" />
                <div class="file-label">
                  <img class="voucher-preview" :src="voucher" v-if="voucher" />
                  <span>{{ voucher ? 'Cambiar comprobante' : 'Comprobante de pago' }}</span>
                  <small>JPG, PNG o foto del celular</small>
                  <input type="file" accept="image/*,.jpg,.jpeg,.png,.webp,.heic,.heif" @change="onFileChange($event, 1)" />
                </div>
                <input
                  v-if="voucher2"
                  v-model="voucher_number2"
                  placeholder="Número de operación del segundo comprobante"
                  @input="onlyVoucher($event, 'voucher_number2')"
                />
                <div class="file-label">
                  <img class="voucher-preview" :src="voucher2" v-if="voucher2" />
                  <span>{{ voucher2 ? 'Cambiar segundo comprobante' : 'Segundo comprobante de pago (opcional)' }}</span>
                  <small>JPG, PNG o foto del celular</small>
                  <input type="file" accept="image/*,.jpg,.jpeg,.png,.webp,.heic,.heif" @change="onFileChange($event, 2)" />
                </div>
                <small v-if="office && office.accounts">{{ office.accounts }}</small>
              </div>

              <div class="pay-box">
                <h4>Resumen de pago</h4>
                <div class="row">
                  <span>{{ mode === 'membership' ? 'Precio de venta' : 'Subtotal' }}</span>
                  <span>S/ {{ money(price) }}</span>
                </div>
                <div class="row" v-if="check">
                  <span>Usar saldo</span>
                  <span>- S/ {{ money(appliedBalance) }}</span>
                </div>
                <div class="row strong">
                  <span>Total a pagar</span>
                  <span>S/ {{ money(remaining) }}</span>
                </div>
              </div>

              <small v-if="error" class="error-message">{{ error }}</small>
              <small v-if="success" class="success-message">
                {{ mode === 'membership' ? 'Venta enviada' : 'Activación enviada' }}
              </small>

              <button class="confirm-btn" v-show="!sending" @click="POST">
                <i class="fas fa-lock"></i>
                {{ mode === 'membership' ? 'Confirmar venta de membresía' : 'Confirmar compra' }}
              </button>
              <button class="confirm-btn" v-show="sending" disabled>Enviando orden ...</button>
            </div>
          </div>
        </aside>
      </div>
    </section>
  </App>
</template>

<script>
import App from "@/views/layouts/App";
import api from "@/api";
import lib from "@/lib";
import ThanksModal from "@/components/ThanksModal";

const FALLBACK_PHOTOS = [
  "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=900&q=70",
  "https://images.unsplash.com/photo-1613490493576-7fde63acd811?auto=format&fit=crop&w=900&q=70",
];

export default {
  components: {
    App,
    ThanksModal,
  },
  data() {
    return {
      current_points: null,
      current_profit: null,
      products: null,
      product: null,
      balance: null,
      _balance: null,
      check: false,
      voucher: null,
      voucher2: null,
      error: null,
      file: null,
      file2: null,
      office: null,
      offices: null,
      loading: true,
      sending: false,
      success: false,
      pending: false,
      tab: null,
      pay_method: null,
      payChoice: null,
      bank: null,
      banks: [],
      date: null,
      voucher_number: null,
      voucher_number2: null,
      notification: null,
      showSuccessModal: false,
      buyerData: {
        dni: "",
        name: "",
        email: "",
        phone: "",
        address: "",
      },
      adjustmentReason: "Promoción",
    };
  },
  computed: {
    session() {
      return this.$store.state.session;
    },
    office_id() {
      return this.$store.state.office_id;
    },
    mode() {
      return this.$route.path === "/membership" ? "membership" : "activation";
    },
    title() {
      return this.mode === "membership" ? "Venta de Membresías" : "Activaciones";
    },
    crumbs() {
      return ["Productos", this.title];
    },
    visibleProducts() {
      if (!this.products) return [];
      return this.products.filter((prod) =>
        this.mode === "activation" ? this.isActivationProduct(prod) : this.isMembershipProduct(prod)
      );
    },
    selectedIndex() {
      const idx = this.visibleProducts.findIndex((prod) => this.product && prod.id === this.product.id);
      return idx < 0 ? 0 : idx;
    },
    price() {
      if (!this.products) return 0;
      return this.products.reduce((sum, item) => sum + item.price * item.total, 0);
    },
    points() {
      if (!this.products) return 0;
      return this.products.reduce((sum, item) => sum + item.points * item.total, 0);
    },
    total() {
      if (!this.products) return 0;
      return this.products.reduce((sum, item) => sum + item.total, 0);
    },
    unavailableBalance() {
      return Math.max(Number(this._balance || 0), 0);
    },
    // en ventas de membresía solo se usa el saldo disponible; en activaciones, también el no disponible
    balancePool() {
      const available = Math.max(Number(this.balance || 0), 0);
      return this.mode === "membership" ? available : available + this.unavailableBalance;
    },
    remaining() {
      const price = Number(this.price) || 0;
      // se redondea a céntimos para que un saldo igual al precio no deje restos como 0.0000001
      const left = Math.round((price - this.appliedBalance) * 100) / 100;
      return left > 0 ? left : 0;
    },
    appliedBalance() {
      if (!this.check) return 0;
      return Math.round(Math.min(this.balancePool, Number(this.price) || 0) * 100) / 100;
    },
    covered() {
      return this.check && Number(this.price) > 0 && this.remaining === 0;
    },
  },
  watch: {
    "$route.path": function () {
      this.error = null;
      this.success = false;
      this.showSuccessModal = false;
      this.buyerData = { dni: "", name: "", email: "", phone: "", address: "" };
      this.clearPayment();
      if (this.products) this.selectDefault();
    },
    covered(value) {
      if (!value) return;
      this.payChoice = null;
      this.pay_method = null;
    },
  },
  async created() {
    const { data } = await api.Activation.GET(this.session);

    this.loading = false;

    if (data.error && data.msg == "invalid session") this.$router.push("/login");

    this.$store.commit("SET_NAME", data.name);
    this.$store.commit("SET_LAST_NAME", data.lastName);
    this.$store.commit("SET_AFFILIATED", data.affiliated);
    this.$store.commit("SET_ACTIVATED", data.activated);
    this.$store.commit("SET__ACTIVATED", data._activated);
    this.$store.commit("SET_PLAN", data.plan);
    this.$store.commit("SET_COUNTRY", data.country);
    this.$store.commit("SET_PHOTO", data.photo);
    this.$store.commit("SET_TREE", data.tree);

    this.current_points = data.points;
    this.current_profit = data.profit;
    this.products = data.products.map((item) => ({ ...item, total: 0 }));
    this.balance = data.balance;
    this.banks = data.banks || [];
    this._balance = data._balance;
    this.offices = data.offices;

    if (this.office_id && this.offices) {
      const match = this.offices.find((item) => item.id == this.office_id);
      this.office = match || null;
    }

    this.selectDefault();
  },
  methods: {
    norm(value) {
      return String(value || "")
        .toUpperCase()
        .normalize("NFD")
        .replace(/[\u0300-\u036f]/g, "");
    },
    isActivationProduct(prod) {
      return this.norm(prod.type).includes("ACTIV");
    },
    isMembershipProduct(prod) {
      return this.norm(prod.type).includes("MEMBRE");
    },
    isSelected(prod) {
      return !!(this.product && this.product.id === prod.id && prod.total > 0);
    },
    isConvenient(prod) {
      return this.mode === "activation" && this.norm(prod.name).includes("ANUAL");
    },
    vigenciaText(prod) {
      if (prod.duration) return prod.duration;
      const name = this.norm(prod.name);
      if (name.includes("ANUAL")) return "12 cierres";
      if (name.includes("MENSUAL")) return "1 cierre";
      return "vigente";
    },
    planBlurb(prod) {
      if (prod.subtitle && String(prod.subtitle).trim()) return prod.subtitle;
      const vigencia = this.vigenciaText(prod);
      if (vigencia === "vigente") return "Mantén tu acceso vigente.";
      return "Mantén tu acceso vigente por " + vigencia + ".";
    },
    shortName(prod) {
      if (prod.title && String(prod.title).trim()) return String(prod.title).trim();
      return String(prod.name || "")
        .replace(/membres[ií]a/gi, "")
        .replace(/activaci[oó]n/gi, "")
        .trim();
    },
    tagline(prod) {
      if (prod.subtitle && String(prod.subtitle).trim()) return prod.subtitle;
      const name = this.norm(prod.name);
      if (name.includes("VIP")) return "Experiencia premium del club";
      return "Acceso a los beneficios del club";
    },
    featuresFor(prod) {
      if (Array.isArray(prod.benefits)) {
        const custom = prod.benefits.map((b) => String(b || "").trim()).filter(Boolean);
        if (custom.length) return custom;
      }

      if (this.isActivationProduct(prod)) {
        const items = [
          "Vigencia: " + this.vigenciaText(prod),
          "Habilita la venta de membresías",
          "Acceso al plan de compensación",
          "Soporte en la plataforma",
        ];
        if (this.isConvenient(prod)) items.push("Mejor relación costo – beneficio");
        return items;
      }

      if (this.norm(prod.name).includes("VIP")) {
        return [
          "Todos los beneficios Estándar",
          "Beneficios premium",
          "Experiencias exclusivas",
          "Atención preferencial",
          "Válida a nivel nacional",
        ];
      }

      return [
        "Acceso al club",
        "Programas y actividades",
        "Beneficios exclusivos",
        "Válida a nivel nacional",
      ];
    },
    cardImage(prod, index) {
      if (prod && prod.img) return prod.img;
      return FALLBACK_PHOTOS[index % FALLBACK_PHOTOS.length];
    },
    selectDefault() {
      const list = this.visibleProducts;
      if (!list.length) {
        this.product = null;
        this.tab = null;
        return;
      }

      let chosen = list[0];
      if (this.mode === "activation") {
        chosen = list.find((prod) => this.norm(prod.name).includes("ANUAL")) || list[0];
      } else {
        chosen =
          list.find((prod) => {
            const name = this.norm(prod.name);
            return name.includes("ESTANDAR") || name.includes("STANDARD");
          }) || list.slice().sort((a, b) => Number(a.price) - Number(b.price))[0];
      }

      this.products.forEach((prod) => {
        prod.total = 0;
      });
      if (!(this.mode === "activation" && this.isAlreadyActivated(chosen))) chosen.total = 1;
      this.product = chosen;
      this.tab = chosen.type;
    },
    selectProduct(product) {
      if (this.mode === "activation" && this.isAlreadyActivated(product)) {
        this.showNotification("Ya posees una activación vigente.");
        return;
      }

      this.products.forEach((prod) => {
        prod.total = 0;
      });
      product.total = 1;
      this.product = product;
      this.tab = product.type;
      this.success = false;
      this.error = null;
    },
    // "Usar mi saldo" es independiente del medio de pago: se marca y desmarca al pulsar,
    // y se puede combinar con transferencia o efectivo (pago mixto)
    toggleBalance() {
      this.error = null;
      this.check = !this.check;
    },
    clearPayment() {
      this.check = false;
      this.payChoice = null;
      this.pay_method = null;
      this.bank = null;
      this.date = null;
      this.voucher_number = null;
      this.voucher_number2 = null;
      this.voucher = null;
      this.voucher2 = null;
      this.file = null;
      this.file2 = null;
    },
    // transferencia / efectivo: se marca al pulsar y se desmarca al volver a pulsar.
    // Elegirlos NO activa el saldo automáticamente.
    setPay(choice) {
      this.error = null;
      this.payChoice = this.payChoice === choice ? null : choice;
      this.pay_method = this.payChoice;
    },
    onlyDigits(field) {
      this.buyerData[field] = String(this.buyerData[field] || "").replace(/[^0-9]/g, "");
    },
    onlyLetters(event) {
      this.buyerData.name = event.target.value.replace(/[0-9]/g, "");
    },
    onlyVoucher(event, field) {
      this[field] = event.target.value.replace(/(?![0-9])./gmi, "");
    },
    scrollTo(id) {
      const el = document.getElementById(id);
      if (el) el.scrollIntoView({ behavior: "smooth", block: "start" });
    },
    money(value) {
      const amount = Number(value) || 0;
      const digits = Number.isInteger(amount) ? 0 : 2;
      return amount.toLocaleString("en-US", {
        minimumFractionDigits: digits,
        maximumFractionDigits: digits,
      });
    },
    onFileChange(e, slot) {
      const selected = e.target.files[0];
      if (!selected) return;

      const name = (selected.name || "").toLowerCase();
      const type = (selected.type || "").toLowerCase();
      const looksImage = !type || type.startsWith("image/") || /\.(jpe?g|png|webp|gif|bmp|heic|heif)$/.test(name);
      if (!looksImage) {
        this.error = "Elige una imagen: JPG, PNG o una foto del celular";
        e.target.value = "";
        return;
      }
      this.error = null;

      const reader = new FileReader();
      reader.onload = (event) => {
        if (slot === 2) this.voucher2 = event.target.result;
        else this.voucher = event.target.result;
      };
      reader.readAsDataURL(selected);

      if (slot === 2) this.file2 = selected;
      else this.file = selected;
    },
    reset() {
      if (this.products) {
        this.products.forEach((product) => {
          product.total = 0;
        });
      }
      this.buyerData = {
        dni: "",
        name: "",
        email: "",
        phone: "",
        address: "",
      };
      this.clearPayment();
      this.office = null;
      this.error = null;
      this.success = false;
      this.selectDefault();
    },
    async POST() {
      if (this.sending) return;

      let { products, office, check, voucher, voucher2, pay_method, bank, date, voucher_number, voucher_number2 } = this;

      if (this.mode === "membership") {
        if (!this.buyerData.dni) return (this.error = "Ingrese DNI del cliente");
        if (!this.buyerData.name) return (this.error = "Ingrese Nombres y Apellidos del cliente");
        if (!this.buyerData.phone) return (this.error = "Ingrese Celular del cliente");
        if (!this.buyerData.email) return (this.error = "Ingrese Correo del cliente");
        if (!this.buyerData.address) return (this.error = "Ingrese Dirección del cliente");
      }

      // si el saldo cubre todo el total, el medio de pago y sus datos sobran
      if (this.covered) {
        pay_method = null;
      }

      // solo se envían comprobantes cuando de verdad se paga por transferencia
      if (pay_method !== "bank") {
        voucher = voucher2 = bank = date = voucher_number = voucher_number2 = null;
      }

      if (pay_method == "bank") {
        if (!bank) return (this.error = "Nombre de banco");
        if (!date) return (this.error = "Fecha de voucher");
        if (!voucher_number) return (this.error = "Número de voucher");
        if (!voucher) return (this.error = "Voucher de pago");
        if (voucher2 && !voucher_number2) {
          return (this.error = "Ingresa el número de operación del segundo comprobante");
        }
        if (voucher2 && String(voucher_number) === String(voucher_number2)) {
          return (this.error = "Los dos comprobantes no pueden tener el mismo número de operación");
        }
      }

      if (!this.total) return (this.error = "Seleccione productos");

      // el saldo solo se usa si la persona lo marcó; si no cubre el total, falta elegir cómo pagar el resto
      if (check && !pay_method && this.remaining > 0) {
        this.error = `El saldo no cubre el total. Restan S/ ${this.money(this.remaining)}: elige transferencia o efectivo.`;
        return;
      }

      if (!check && !pay_method) return (this.error = "Seleccione Medio de Pago");

      this.error = null;
      this.sending = true;

      const selectedProduct = products.find((item) => item.total > 0);
      const isSale =
        selectedProduct &&
        (selectedProduct.type === "TERRENO" ||
          this.norm(selectedProduct.type).includes("MEMBRE"));

      if (voucher) voucher = await lib.upload(this.file, this.file.name, "activations");
      if (voucher2) voucher2 = await lib.upload(this.file2, this.file2.name, "activations");

      let response;
      const payload = {
        products,
        voucher,
        voucher2,
        office: office ? office.id : null,
        check,
        pay_method,
        bank,
        date,
        voucher_number,
        voucher_number2: voucher2 ? voucher_number2 : null,
        buyerData: this.buyerData,
      };

      if (isSale) response = await api.Sales.POST(this.session, payload);
      else response = await api.Activation.POST(this.session, payload);

      this.sending = false;

      if (response && response.data && response.data.error) {
        this.error = response.data.msg || response.data.error;
        return;
      }

      if (!isSale && check && this.remaining === 0) {
        this.$store.commit("SET_ACTIVATED", true);
        this.$store.commit("SET__ACTIVATED", true);
      }

      this.reset();
      this.showSuccessModal = true;
      await this.refreshBalance();
    },
    async refreshBalance() {
      const { data } = await api.Activation.GET(this.session);
      if (!data || data.error) return;
      this.balance = data.balance;
      this._balance = data._balance;
    },
    isAlreadyActivated(prod) {
      if (!this.isActivationProduct(prod)) return false;
      const name = this.norm(prod.name);
      const isMembership = name.includes("MEMBRESIA") || name.includes("CLUB");
      if (isMembership && this.$store.state._activated) return true;
      if (!isMembership && this.$store.state.activated) return true;
      return false;
    },
    showNotification(msg) {
      this.notification = msg;
      setTimeout(() => {
        this.notification = null;
      }, 3000);
    },
  },
};
</script>

<style lang="stylus">
.custom-notification
  position fixed
  top 20px
  right 20px
  background #e74c3c
  color white
  padding 15px 25px
  border-radius 8px
  box-shadow 0 4px 6px rgba(0,0,0,0.1)
  z-index 1000
  font-weight 500

</style>

<style src="@/assets/style/activation-catalog.css"></style>
