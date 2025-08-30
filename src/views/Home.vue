<script setup lang="ts">
// No props for now; pure SPA home view
</script>

<template>
  <div class="min-h-full bg-gray-50 text-gray-900">
    <!-- Header -->
    <header class="border-b bg-white">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4">
        <div class="flex items-center gap-3">
          <img src="/vite.svg" alt="Logo" class="h-8 w-8" />
          <span class="text-lg font-semibold">Dunia Games</span>
        </div>
        <nav class="hidden gap-6 text-sm md:flex">
          <a href="#features" class="hover:text-blue-600">Features</a>
          <a href="#pricing" class="hover:text-blue-600">Pricing</a>
          <a href="#contact" class="hover:text-blue-600">Contact</a>
        </nav>
        <div class="flex items-center gap-3">
          <button class="rounded-md px-3 py-1.5 text-sm font-medium text-gray-700 hover:text-gray-900">Sign in</button>
          <button class="rounded-md bg-blue-600 px-3 py-1.5 text-sm font-semibold text-white shadow hover:bg-blue-700">Get Started</button>
        </div>
      </div>
    </header>

    <!-- Hero -->
    <section class="mx-auto max-w-7xl px-6 py-16 sm:py-24">
      <div class="grid items-center gap-10 sm:grid-cols-2">
        <div>
          <h1 class="text-4xl font-extrabold tracking-tight sm:text-5xl">
            Level up your gaming experience
          </h1>
          <p class="mt-4 text-base text-gray-600 sm:text-lg">
            Explore curated content, track achievements, and connect with your squad — all in one place.
          </p>
          <div class="mt-8 flex flex-wrap gap-3">
            <a href="#get-started" class="inline-flex items-center rounded-md bg-blue-600 px-5 py-2.5 text-sm font-semibold text-white shadow hover:bg-blue-700">
              Start Free Trial
            </a>
            <a href="#learn-more" class="inline-flex items-center rounded-md border border-gray-300 bg-white px-5 py-2.5 text-sm font-semibold text-gray-700 hover:bg-gray-50">
              Learn More
            </a>
          </div>
        </div>
        <div class="relative">
          <div class="aspect-[4/3] w-full overflow-hidden rounded-xl border bg-white shadow-sm">
            <img src="/vite.svg" alt="App preview" class="h-full w-full object-contain p-10" />
          </div>
        </div>
      </div>
    </section>

    <!-- Features -->
    <section id="features" class="border-t bg-white py-16 sm:py-20">
      <div class="mx-auto max-w-7xl px-6">
        <div class="mb-10 text-center">
          <h2 class="text-2xl font-bold sm:text-3xl">Everything you need</h2>
          <p class="mt-2 text-gray-600">Simple tools to boost your play.</p>
        </div>
        <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <div class="rounded-lg border p-6 shadow-sm">
            <div class="mb-3 rounded-md bg-blue-50 p-2 text-blue-600">Analytics</div>
            <h3 class="font-semibold">Match Insights</h3>
            <p class="mt-1 text-sm text-gray-600">Track K/D, win rates, and trends over time.</p>
          </div>
          <div class="rounded-lg border p-6 shadow-sm">
            <div class="mb-3 rounded-md bg-blue-50 p-2 text-blue-600">Social</div>
            <h3 class="font-semibold">Team Hub</h3>
            <p class="mt-1 text-sm text-gray-600">Coordinate with friends and share highlights.</p>
          </div>
          <div class="rounded-lg border p-6 shadow-sm">
            <div class="mb-3 rounded-md bg-blue-50 p-2 text-blue-600">Library</div>
            <h3 class="font-semibold">Game Tracker</h3>
            <p class="mt-1 text-sm text-gray-600">Manage your library and wishlist with ease.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t bg-white">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-6 py-6 text-sm text-gray-600">
        <p>© {{ new Date().getFullYear() }} Dunia Games. All rights reserved.</p>
        <div class="flex gap-4">
          <a href="#privacy" class="hover:text-gray-800">Privacy</a>
          <a href="#terms" class="hover:text-gray-800">Terms</a>
        </div>
      </div>
    </footer>
  </div>
  
</template>

<style scoped>
/* No extra styles; all Tailwind utility classes */
</style>

