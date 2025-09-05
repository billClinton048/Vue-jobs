<template>
  <Herosection />
  <HomeCards />
  <JobListings :limit="3" :show-button="true"/>
</template>

<script setup>
import Herosection from '@/components/Herosection.vue';
import HomeCards from '@/components/HomeCards.vue';
import JobListings from '@/components/JobListings.vue';
</script>
