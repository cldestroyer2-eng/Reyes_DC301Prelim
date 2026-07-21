<script setup>
import { ref } from 'vue'

const courses =  ref([
    'BSIT', 'BSN', 'BSHM', 'CRIM', 'BSCS'
])
</script>

<template>
    <div>
        <ul>
            <li v-for="course in courses">{{ course }}</li>
        </ul>
    </div>
</template>