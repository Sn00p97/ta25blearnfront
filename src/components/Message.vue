<script setup>
import { computed } from 'vue';

// Taaskasutatav Bulma "message" komponent.
// Kasutus: <Message title="Pealkiri" color="success" size="medium" @close="...">Sisu</Message>
let props = defineProps({
    title: {
        type: String,
        default: ''
    },
    color: {
        type: String,
        validator(value) {
            return [
                'dark',
                'primary',
                'link',
                'info',
                'success',
                'warning',
                'danger',
            ].includes(value);
        }
    },
    size: {
        type: String,
        default: 'normal',
        validator(value) {
            return ['small', 'normal', 'medium', 'large'].includes(value);
        }
    },
    closable: {
        type: Boolean,
        default: true
    }
});

defineEmits(['close']);

let cssClass = computed(() => {
    let classes = [];
    if (props.color) classes.push('is-' + props.color);
    if (props.size !== 'normal') classes.push('is-' + props.size);
    return classes;
});
</script>

<template>
    <article class="message" :class="cssClass">
        <div v-if="title || closable" class="message-header">
            <p>{{ title }}</p>
            <button v-if="closable" class="delete" aria-label="delete" @click="$emit('close')"></button>
        </div>
        <div class="message-body">
            <slot></slot>
        </div>
    </article>
</template>
