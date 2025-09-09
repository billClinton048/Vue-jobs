<template>
  <section v-if="!state.isLoading">
    <div class="grid grid-cols-3 gap-5 max-w-7xl mx-auto px-2 py-3 bg-blue-50">
      <!-- Main div -->
      <div class="bg-white col-span-2 flex flex-col gap-10">
        <div>
          <p>{{ state.job.type }}</p>
          <h1>Senior dev</h1>
          <p>{{ state.job.location }}</p>
        </div>
        <div class="bg-red-50">
          <h2>{{ state.job.title }}</h2>
          <p>{{ state.job.description }}</p>

          <p>{{ state.job.salary }} / Year</p>
        </div>
      </div>

      <!-- Side Bar -->
      <div class="col-span-1">
        <div class="border-b pb-3 border-gray-500">
          <h2>Company Info</h2>
          <h3>{{ state.job.company.name  }}</h3>
          <p>{{ state.job.company.description }}</p>
        </div>

        <!-- Contact Info -->
        <div class="bg-green-50 pt-5">
          <p>Contact Email</p>
          <p>{{ state.job.company.contactEmail }}</p>
          <p>Contact Phone</p>
          <p>{{ state.job.company.contactPhone }}</p>
        </div>

        <!-- Manage Job -->
         <div class="flex flex-col gap-2">
            <button>Edit Job</button>
            <button>Delete Job</button>
         </div>
      </div>
    </div>
  </section>
  <div v-else class="text-center py-6 ">
    <PulseLoader  />
  </div>
</template>

<script setup>
import PulseLoader from 'vue-spinner/src/PulseLoader.vue';
import { onMounted, reactive } from 'vue';
import { useRoute, RouterLink } from 'vue-router';
import axios from 'axios';

const route = useRoute();
const jobId = route.params.id;

const state = reactive({
    job: {},
    isLoading : true
})

onMounted(async() => {
  try {
    const response = await axios.get(`/api/jobs/${jobId}`);
    state.job = response.data;
    
  } catch (error) {
    console.error('Error fetching job')
    
  } finally{
    state.isLoading = false
  }
})
</script>
