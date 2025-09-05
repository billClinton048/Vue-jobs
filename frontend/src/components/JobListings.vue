<template>
  <section class="bg-blue-50 px-4 py-6">
    <div class="container-xl lg:container m-auto">
      <h2 class="text-3xl font-bold text-green-600 mb-5 text-center">Browse Jobs</h2>

      <div class="grid grid-cols-1 gap-6 md:grid-cols-3">
        <JobListing v-for="job in jobs.slice(0, limit || jobs.length)" :key="job.id" :job="job" />
      </div>
    </div>
  </section>
  <section v-if="showButton" class="m-auto max-w-lg my-10 px-6">

    <RouterLink to="/about" class="block bg-black text-white text-center px-6 py-4 rounded-lg hover:bg-gray-700"> View All Jobs</RouterLink>
  </section>
</template>

<script setup>
import JobData from "@/jobs.json";
import JobListing from "./JobListing.vue";
import { ref } from "vue";
import { RouterLink } from "vue-router";

const jobs = ref(JobData);

defineProps({
    limit:Number,
    showButton : {
        type: Boolean,
        default: false
    }
})
</script>
