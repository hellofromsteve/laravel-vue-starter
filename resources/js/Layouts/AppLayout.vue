<script setup>

</script>

<template>
    <div class="min-h-screen flex flex-col">
        <!-- Navbar -->
        <header class="bg-white shadow">
            <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
                <div class="flex h-16 items-center justify-between">

                    <!-- Left nav -->
                    <nav class="flex space-x-8">
                        <a href="#" class="text-gray-900 font-medium hover:text-indigo-600">Home</a>
                        <a href="#" class="text-gray-500 hover:text-indigo-600">About</a>
                        <a href="#" class="text-gray-500 hover:text-indigo-600">Teams</a>
                        <a href="#" class="text-gray-500 hover:text-indigo-600">Contact</a>
                    </nav>

                    <!-- Right nav -->
                    <div>
                        <a href="#" class="text-gray-500 hover:text-indigo-600 font-medium">Login</a>
                    </div>
                </div>
            </div>
        </header>

        <!-- Page content -->
        <main class="flex-1 p-6">
            <slot />
        </main>
    </div>
</template>
