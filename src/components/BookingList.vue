<script setup>
defineProps({
  bookings: {
    type: Array,
    default: () => [],
  },
})
</script>

<template>
  <section class="card">
    <h2>Список бронювань</h2>
    <p v-if="!bookings.length">Поки що немає бронювань.</p>
    <ul v-else class="bookings">
      <li v-for="booking in bookings" :key="booking.id">
        {{ booking.name }} — {{ booking.offerName }} ({{ booking.seats }})
      </li>
    </ul>
  </section>
</template>
