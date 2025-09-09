<template>
  <div class="bg-white rounded-lg shadow-md relative">
    <div class="p-4">
      <div class="mb-6">
        <div class="text-gray-600 my-2">
          {{ job.type }}
        </div>
        <h3 class="text-xl font-bold">
          {{ job.title }}
        </h3>
      </div>

      <div class="mb-5">
        {{ trancateDescription }}
      </div>

      <button @click ="toggleFullDescription" class ="text-green-500 hover:text-green-700 mb-5">{{ showFullDescription ? "Less": "More"}} </button>

      <h3>
        {{ job.salary }} / Year
      </h3>

      <div class="border border-gray-100 mb-5 mt-2"></div>
      <div>
        {{ job.location }}
      </div>

      <RouterLink :to="'/jobs/' + job.id"> Read More</RouterLink>
    </div>
  </div>
</template>

<script setup>
import { computed, ref } from 'vue';
import { RouterLink } from 'vue-router';
const prop = defineProps({
  job: Object,
});

const showFullDescription = ref(false)

const toggleFullDescription = () => {
  showFullDescription.value = !showFullDescription.value
}

const trancateDescription =  computed(() => {
  let description = prop.job.description;
  if(!showFullDescription.value){
    description = description.substring(0, 90) + '...';
  }

  return description
})
</script>
