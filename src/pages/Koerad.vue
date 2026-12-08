<script setup>
import axios from 'axios';
import { ref, onMounted } from 'vue';
import Message from '../components/Message.vue';
import DogCard from '../components/DogCard.vue';

let breeds = ref([]);
let breed = ref('husky');
let images = ref([]);
let loading = ref(false);
let error = ref('');

onMounted(async () => {
    let data = await getDogs('https://dog.ceo/api/breeds/list/all');
    if (data) {
        breeds.value = Object.keys(data);
    }
    newDogs();
});

async function getDogs(url) {
    loading.value = true;
    error.value = '';
    try {
        let res = await axios.get(url);
        return res.data.message;
    } catch (e) {
        error.value = 'Andmeid ei õnnestunud laadida: ' + e.message;
    } finally {
        loading.value = false;
    }
}

async function newDogs() {
    let data = await getDogs('https://dog.ceo/api/breed/' + breed.value + '/images/random/6');
    if (data) {
        images.value = data;
    }
}
</script>

<template>
    <h1 class="title">Koerad</h1>

    <div class="field is-grouped">
        <div class="control">
            <div class="select">
                <select v-model="breed" @change="newDogs">
                    <option v-for="b in breeds" :key="b" :value="b">{{ b }}</option>
                </select>
            </div>
        </div>
        <div class="control">
            <button class="button is-primary" :class="{ 'is-loading': loading }" @click="newDogs">Uued pildid</button>
        </div>
    </div>

    <Message v-if="error" color="danger" title="Viga" :closable="false">{{ error }}</Message>
    <Message v-else-if="loading && images.length === 0" color="info" title="Laadimine" :closable="false">Laen pilte...</Message>

    <div class="columns is-multiline">
        <div class="column is-4" v-for="image in images" :key="image">
            <DogCard :image="image" :breed="breed"></DogCard>
        </div>
    </div>
</template>
