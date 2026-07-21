<script setup>
import { ref } from 'vue'

const image = ref("https://img.magnific.com/premium-vector/online-courses-logo-design-template_145155-3684.jpg")

</script>

<template>
<div>
    <br>
    <img :src="image" alt="Logo" style="width: 100px; height=100px;">
</div>
</template>