<script setup>
import { ref } from 'vue';
import Message from '../components/Message.vue';

let colors = ['dark', 'primary', 'link', 'info', 'success', 'warning', 'danger'];
let sizes = ['small', 'normal', 'medium', 'large'];

// Iga värvi teade on alguses nähtav, sulgemisel peidetakse
let visible = ref(Object.fromEntries(colors.map(color => [color, true])));

function showAll() {
    for (let color of colors) {
        visible.value[color] = true;
    }
}
</script>

<template>
    <h1>Värvid</h1>
    <button class="button is-small mb-3" @click="showAll">Näita kõiki uuesti</button>
    <template v-for="color in colors" :key="color">
        <Message v-if="visible[color]" :color="color" :title="'Teade: ' + color" @close="visible[color] = false">
            See on <strong>{{ color }}</strong> värvi teade. Vajuta ristile, et see sulgeda.
        </Message>
    </template>

    <h1>Suurused</h1>
    <Message v-for="size in sizes" :key="size" :size="size" color="info" :title="'Suurus: ' + size" :closable="false">
        See on <strong>{{ size }}</strong> suurusega teade.
    </Message>

    <h1>Ilma pealkirjata</h1>
    <Message color="warning" :closable="false">
        Kui pealkirja pole ja closable on false, kuvatakse ainult sisu.
    </Message>

    <h1>Props'i valideerimine</h1>
    <p>
        Vale väärtus (nt <code>color="purple"</code> või <code>size="huge"</code>) annab arendusrežiimis
        konsooli hoiatuse <code>Invalid prop: custom validator check failed</code>.
    </p>
    <Message color="purple" size="huge" title="Vale props" :closable="false">
        Selle teate props'id ei läbi valideerimist – vaata brauseri konsooli.
    </Message>
</template>
