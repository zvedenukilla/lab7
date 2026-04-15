<template>
  <div class="list-block">
    <h2>Список бронювань</h2>

    <div v-if="bookings.length === 0">
      Поки що немає бронювань.
    </div>

    <div v-for="(booking, index) in bookings" :key="index" class="booking-item">
      <p><strong>Клієнт:</strong> {{ booking.customer }}</p>
      <p><strong>Пропозиція:</strong> {{ booking.offer }}</p>
      <p><strong>Ціна:</strong> {{ booking.price }} $</p>
    </div>
  </div>
</template>

<script>
export default {
  name: "BookingList",
  props: ["bookings"]
};
</script>

<style scoped>
.list-block {
  background: #151d35;
  padding: 20px;
  border-radius: 12px;
}

.booking-item {
  background: #22305c;
  margin-top: 10px;
  padding: 15px;
  border-radius: 10px;
}
</style>