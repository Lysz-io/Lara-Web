<script setup>
import { Head } from '@inertiajs/vue3';
import FrontendLayout from '@/Layouts/FrontendLayout.vue';
defineOptions({ layout: FrontendLayout });
</script>

<template>
    <Head title="Products" />
    <div class="max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-6">Our Products</h2>
        <div class="grid grid-cols-3 gap-6">
            <!-- Simple Product Cards -->
            <div class="bg-white p-6 rounded shadow" v-for="n in 3" :key="n">
                <h3 class="font-bold text-lg">Product {{ n }}</h3>
                <p class="text-gray-600">This is a great item.</p>
                <span class="block mt-4 text-blue-600 font-bold">$99.00</span>
            </div>
        </div>
    </div>
</template>
