<script setup>
import { Head } from '@inertiajs/vue3';
import FrontendLayout from '@/Layouts/FrontendLayout.vue';
defineOptions({ layout: FrontendLayout });
</script>

<template>
    <Head title="About" />
    <div class="max-w-7xl mx-auto px-4">
        <h1 class="text-3xl font-bold mb-4">About Us</h1>
        <p>This website was created to help a friend learn Laravel!</p>
    </div>
</template>

