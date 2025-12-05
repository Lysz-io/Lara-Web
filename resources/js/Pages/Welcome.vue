<script setup>
import { Head } from '@inertiajs/vue3';
import FrontendLayout from '@/Layouts/FrontendLayout.vue';
defineOptions({ layout: FrontendLayout });
</script>

<template>
    <Head title="Home" />
    <div class="max-w-7xl mx-auto px-4 text-center">
        <h1 class="text-5xl font-bold text-gray-900 mb-6">Welcome to Lara-Web!</h1>
        <p class="text-xl text-gray-500 mb-8">Built with Laravel 12 and Vue 3.</p>
        <a href="/products" class="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700">Check Products</a>
    </div>
</template>