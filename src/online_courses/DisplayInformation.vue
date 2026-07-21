<script setup>
import {ref} from 'vue'

const display = ref([
    'Learner Name', 'Program', 'Learning Track', 'Student ID'
]);
</script>

<template>
    <div v-for="displays in display" :key="displays">
        {{ displays }}

    </div>
</template>