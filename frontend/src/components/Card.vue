<template>
    <div :class="`${bg} bg-gray-100 rounded-lg p-6 shadow-md`">
        <slot></slot>
    </div>
</template>

<script setup>
defineProps({
    bg: {
        type: String,
        default: "bg-gray-100"
    }
})

</script>
