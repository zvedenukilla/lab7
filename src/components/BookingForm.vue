<template>
  <div class="form-block">
    <h2>Форма бронювання</h2>

    <label>Ім'я клієнта:</label>
    <input type="text" v-model="customerName" />

    <label>Оберіть пропозицію:</label>
    <select v-model="selectedOfferId">
      <option disabled value="">Оберіть варіант</option>
      <option v-for="offer in offers" :key="offer.id" :value="offer.id">
        {{ offer.name }} - {{ offer.price }} $
      </option>
    </select>

    <button @click="submitBooking">Забронювати</button>

    <div v-if="selectedOffer" class="selected">
      <h3>Обрана пропозиція</h3>
      <p>{{ selectedOffer.name }} - {{ selectedOffer.price }} $</p>
    </div>
  </div>
</template>

<script>
export default {
  name: "BookingForm",
  props: ["offers"],
  data() {
    return {
      customerName: "",
      selectedOfferId: ""
    };
  },
  computed: {
    selectedOffer() {
      return this.offers.find(o => o.id === this.selectedOfferId);
    }
  },
  methods: {
    submitBooking() {
      if (!this.customerName || !this.selectedOfferId) {
        alert("Заповніть усі поля!");
        return;
      }

      this.$emit("add-booking", {
        customer: this.customerName,
        offer: this.selectedOffer.name,
        price: this.selectedOffer.price
      });

      this.customerName = "";
      this.selectedOfferId = "";
    }
  }
};
</script>

<style scoped>
.form-block {
  background: #151d35;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

input, select {
  width: 100%;
  padding: 10px;
  margin: 8px 0 15px 0;
  border: none;
  border-radius: 8px;
}

button {
  background: #6c63ff;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 8px;
  cursor: pointer;
}

.selected {
  margin-top: 15px;
  background: #22305c;
  padding: 15px;
  border-radius: 10px;
}
</style>