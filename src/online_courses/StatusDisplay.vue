<script setup>
import { ref } from 'vue'

const status = ref(true)
</script>

<template>
    <div>
        <h1>Status</h1>
        <p v-if="status == true">In Progress</p>
        <p v-else>Completed</p>
    </div>
</template>