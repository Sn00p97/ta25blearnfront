<script setup>
const props = defineProps({
    image: {
        type: String,
        required: true
    },
    breed: {
        type: String,
        default: ''
    }
});
</script>

<template>
    <div class="card">
        <div class="card-image">
            <figure class="image is-4by3">
                <img :src="props.image" :alt="props.breed">
            </figure>
        </div>
        <div class="card-content">
            <p class="title is-5">{{ props.breed }}</p>
        </div>
    </div>
</template>

<style scoped>
img {
    object-fit: cover;
}
</style>
