<script setup>
import { ref , computed } from 'vue'

const courses =  ref([
    'BSIT', 'BSN', 'BSHM', 'CRIM', 'BSCS'
])

</script>

<template>
    <div>
        <h3 v-if="courses >= 5">Advanced Learner</h3>
        <h3 v-else>Beginner Learner</h3>
    </div>
</template>