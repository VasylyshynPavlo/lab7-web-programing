<script setup>
import { computed, ref } from 'vue'
import BookingList from './BookingList.vue'
import moonImg from '../assets/hero.png'

const companyName = 'Relecloud'

const offers = ref([
    { id: 'basic', name: 'Старт', price: 120000, seats: 4 },
    { id: 'family', name: 'Сімейний', price: 180000, seats: 0 },
    { id: 'vip', name: 'VIP', price: 260000, seats: 2 },
])

const selectedOfferId = ref(offers.value[0].id)
const customerName = ref('')
const email = ref('')
const seats = ref(1)
const message = ref('')
const showThanks = ref(false)
const bookings = ref([])

const selectedOffer = computed(() =>
    offers.value.find((offer) => offer.id === selectedOfferId.value),
)

function pickOffer(offerId) {
    selectedOfferId.value = offerId
    const offer = offers.value.find((item) => item.id === offerId)
    message.value = offer ? `Обрано: ${offer.name}` : ''
}

function submitBooking() {
    showThanks.value = false
    const offer = selectedOffer.value

    if (!offer || offer.seats === 0) {
        message.value = 'Немає місць для цієї пропозиції.'
        return
    }

    bookings.value.push({
        id: Date.now(),
        name: customerName.value,
        email: email.value,
        seats: seats.value,
        offerName: offer.name,
    })

    showThanks.value = true
    message.value = 'Бронювання додано.'
    customerName.value = ''
    email.value = ''
    seats.value = 1
}
</script>

<template>
    <div class="page">
        <h1>{{ companyName }}: подорож на Місяць</h1>
        
        <section class="card">
            <h2>Пропозиції</h2>
            <ul class="offers">
                <li v-for="offer in offers" :key="offer.id" class="offer">
                    <div>
                        <strong>{{ offer.name }}</strong>
                        <div class="price">{{ offer.price }} $</div>
                    </div>
                    <div class="actions">
                        <span>Місць: {{ offer.seats }}</span>
                        <button v-if="offer.seats > 0" type="button" @click="pickOffer(offer.id)">
                            Забронювати
                        </button>
                        <span v-else class="sold">Немає місць</span>
                    </div>
                </li>
            </ul>
            <p v-if="message" class="message">{{ message }}</p>
        </section>

        <section class="card">
            <h2>Форма бронювання</h2>
            <form class="form" @submit.prevent="submitBooking">
                <label>
                    Ім'я
                    <input v-model="customerName" type="text" required />
                </label>
                <label>
                    Email
                    <input v-model="email" type="email" required />
                </label>
                <label>
                    Пропозиція
                    <select v-model="selectedOfferId">
                        <option v-for="offer in offers" :key="offer.id" :value="offer.id">
                            {{ offer.name }} — {{ offer.price }} $
                        </option>
                    </select>
                </label>
                <label>
                    Кількість місць
                    <input v-model.number="seats" type="number" min="1" required />
                </label>
                <button type="submit">Додати бронювання</button>
            </form>

            <div class="selected">
                <h3>Обрана пропозиція</h3>
                <p v-if="selectedOffer">
                    {{ selectedOffer.name }} — {{ selectedOffer.price }} $ (місць:
                    {{ selectedOffer.seats }})
                </p>
            </div>

            <p v-if="showThanks" class="message">Бронювання додано!</p>
        </section>

        <BookingList :bookings="bookings" />
    </div>
</template>
