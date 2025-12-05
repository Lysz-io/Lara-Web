<script setup>
import { Head } from '@inertiajs/vue3';
import FrontendLayout from '@/Layouts/FrontendLayout.vue';
defineOptions({ layout: FrontendLayout });
</script>

<template>
    <Head title="Contact" />
    <div class="max-w-7xl mx-auto px-4">
        <h1 class="text-3xl font-bold mb-4">Contact Us</h1>
        <form class="space-y-4 max-w-md">
            <input type="text" placeholder="Name" class="w-full border p-2 rounded">
            <input type="email" placeholder="Email" class="w-full border p-2 rounded">
            <textarea placeholder="Message" class="w-full border p-2 rounded"></textarea>
            <button class="bg-blue-600 text-white px-4 py-2 rounded">Send</button>
        </form>
    </div>
</template>