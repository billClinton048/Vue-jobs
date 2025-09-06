<template>
  <section class="textx-center flex flex-col justify-center items-center h-96">
    <h1 class="text-6xl font-bold mb-4">404 Not Found</h1>
    <p class="text-xl mb-5">This page does not exist</p>
    <RouterLink to="/"
    class="text-white bg-green-600 hover:bg-green-700 px-3 py-3 mt-4 rounded-lg">
        Go Back
    </RouterLink>
  </section>
</template>

<script setup>
import { RouterLink } from "vue-router";
</script>
