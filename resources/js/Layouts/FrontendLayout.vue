<script setup>
import { Link } from '@inertiajs/vue3';
</script>

<template>
    <div class="min-h-screen bg-gray-50">
        <nav class="bg-white shadow-sm border-b">
            <div class="max-w-7xl mx-auto px-4">
                <div class="flex justify-between h-16">
                    <div class="flex items-center">
                        <Link href="/" class="text-xl font-bold text-blue-600">Lara-Web</Link>
                    </div>
                    <div class="flex items-center space-x-6">
                        <Link href="/" class="text-gray-600 hover:text-blue-600">Home</Link>
                        <Link href="/products" class="text-gray-600 hover:text-blue-600">Products</Link>
                        <Link href="/about" class="text-gray-600 hover:text-blue-600">About</Link>
                        <Link href="/contact" class="text-gray-600 hover:text-blue-600">Contact</Link>
                    </div>
                </div>
            </div>
        </nav>
        <main class="py-10">
            <slot />
        </main>
    </div>
</template>