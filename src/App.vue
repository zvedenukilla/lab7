<template>
  <div id="app">
    <HostInfo />
    <BookingForm :offers="offers" @add-booking="addBooking" />
    <BookingList :bookings="bookings" />
  </div>
</template>

<script>
import HostInfo from "./components/Host.vue";
import BookingForm from "./components/BookingForm.vue";
import BookingList from "./components/BookingList.vue";

export default {
  name: "App",
  components: {
    HostInfo,
    BookingForm,
    BookingList
  },
  data() {
    return {
      offers: [
        { id: 1, name: "Стандартний тур", price: 500000 },
        { id: 2, name: "VIP-тур", price: 1000000 },
        { id: 3, name: "Сімейний пакет", price: 1800000 }
      ],
      bookings: []
    };
  },
  methods: {
    addBooking(booking) {
      this.bookings.push(booking);
    }
  }
};
</script>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #0b1020;
  color: white;
}

#app {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
}
</style>