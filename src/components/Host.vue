<template>
  <div class="host">
    <h1>Relecloud</h1>
    <h2>Подорож на Місяць</h2>
    <img src="https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?auto=format&fit=crop&w=1000&q=80" alt="Moon trip">
    <p>Ласкаво просимо до сервісу бронювання подорожей на Місяць!</p>
  </div>
</template>


<script>
export default {
  name: "HostInfo"
};
</script>

<style scoped>
.host {
  text-align: center;
  background: #151d35;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

img {
  width: 100%;
  max-width: 500px;
  border-radius: 12px;
  margin: 15px 0;
}
</style>