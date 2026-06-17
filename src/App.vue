<!-- Email validtor Banner -->
<script setup>
import { ref } from "vue";
const isEmailVerified = ref(false);
</script>
<template>
  <input type="email" v-model="email" placeholder="Please enter the email" />
</template>
