<script setup>
import { ref } from 'vue'

const completedLessons= ref (0)

const complete = () => {
    completedLessons.value += 1
}

const undo = () => {
    if (completedLessons.value > 0) {
        completedLessons.value -= 1
    }
}

</script>

<template>
    <div>
    <h1>Lessons</h1>

    <p>Completed Lessons: {{ completedLessons }}</p>
    <button type="button" @click="complete">Complete</button>
     <button type="button" @click="undo">Undo</button>
     </div>
</template>

