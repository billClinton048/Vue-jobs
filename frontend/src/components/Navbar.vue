<template>
  <nav class="bg-green-700 border-b border-green-500">
    <div class="max-w-7xl mx-auto px-2 md:px-6 lg:px-8">
      <div class="flex h-20 justify-center items-center">
        <div class="flex flex-1 justify-center items-center md:items-stretch md:justify-start">
          <RouterLink class="flex flex-shrink-0 items-center mr-4" to="/">
            <img class="h-10 w-auto" src="" alt="Logo Here" />
            <span class="hidden text-white text-2xl font-bold ml-2 md:block">Vue Jobs</span>
          </RouterLink>
          <div class="md:ml-auto">
            <div class="flex space-x-2">
              <RouterLink :class="[isActiveLink('/') ? 'bg-green-900' : 'hover:bg-gray-700 hover:text-white', 'text-white','py-2','px-3','rounded-md']" to="/"
                >Home</RouterLink
              >
              <RouterLink to="/about" :class="[isActiveLink('/about') ? 'bg-green-900' : 'hover:bg-gray-700 hover:text-white', 'text-white','py-2','px-3','rounded-md']" 
                >About</RouterLink
              >
              <RouterLink to="/add/job" :class="[isActiveLink('/add/job') ? 'bg-green-900' : 'hover:bg-gray-700 hover:text-white', 'text-white','py-2','px-3','rounded-md']" 
                >Add job</RouterLink
              >
            </div>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { RouterLink, useRoute } from "vue-router";

const isActiveLink = (routePath) => {
  const route = useRoute();
  return route.path === routePath;
};
</script>
