<script setup>
import axios from 'axios';
import { ref, onMounted } from 'vue';
import Message from '../components/Message.vue';
import DogCard from '../components/DogCard.vue';

let images = ref([]);
let loading = ref(false);
let error = ref('');

onMounted(() => {
    getDogs('https://dog.ceo/api/breed/husky/images/random/6');
});

async function getDogs(url) {
    loading.value = true;
    error.value = '';
    try {
        let res = await axios.get(url);
        images.value = res.data.message;
    } catch (e) {
        error.value = 'Pilte ei õnnestunud laadida: ' + e.message;
    } finally {
        loading.value = false;
    }
}
</script>

<template>
    <h1 class="title">Koerad</h1>

    <Message v-if="error" color="danger" title="Viga" :closable="false">{{ error }}</Message>
    <Message v-else-if="loading" color="info" title="Laadimine" :closable="false">Laen pilte...</Message>

    <div v-else class="columns is-multiline">
        <div class="column is-4" v-for="image in images" :key="image">
            <DogCard :image="image" breed="husky"></DogCard>
        </div>
    </div>
</template>
