<template>
  <section class="py-2">
    <div class="container-xl lg-container m-auto">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-2 p-2 rounded-2xl">
        <!-- developers div -->
        <Card>
          <h2 class="text-2xl font-bold">For Developer</h2>
          <p class="mt-2 mb-4">Browse our vue jobs and start you career today</p>

          <RouterLink
            to="/about"
            class="inline-block bg-black text-white rounded-lg px-4 py-2 hover:bg-gray-700"
            >Browse Jobs</RouterLink
          >
        </Card>

        <!-- Employers div -->
        <Card bg="bg-green-100">
          <h2 class="text-2xl font-bold">For Employers</h2>
          <p class="mt-2 mb-4">Browse our vue jobs and start you career today</p>

          <RouterLink
            to="/add/job"
            class="inline-block bg-green-500 text-white rounded-lg px-4 py-2 hover:bg-green-600"
            >Add Jobs</RouterLink
          >
        </Card>
      </div>
    </div>
  </section>
</template>

<script setup>
import Card from "./Card.vue";
import { RouterLink } from "vue-router";
</script>
