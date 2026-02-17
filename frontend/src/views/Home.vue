<template>
    <div class="bg-white">
      <!-- Navbar -->
      <nav class="flex items-center justify-between px-6 py-4 border-b">
        <div class="text-2xl font-bold text-indigo-600">ZEWD</div>
        <div class="space-x-4">
          <router-link to="/login" class="text-gray-600 hover:text-indigo-600">Login</router-link>
          <router-link to="/register" class="px-4 py-2 bg-indigo-600 text-white rounded hover:bg-indigo-700">Get Started</router-link>
        </div>
      </nav>
  
      <!-- Hero Section -->
      <header class="text-center py-20 px-4">
        <h1 class="text-5xl font-extrabold text-gray-900 mb-6">Master Your Future with <span class="text-indigo-600">ZEWD</span></h1>
        <p class="text-xl text-gray-600 mb-8">The ultimate platform for independent teachers and eager students.</p>
        <div class="space-x-4">
            <router-link to="/register" class="px-8 py-3 bg-indigo-600 text-white text-lg rounded-full hover:bg-indigo-700 shadow-lg">Start Teaching</router-link>
            <router-link to="/login" class="px-8 py-3 bg-white text-indigo-600 text-lg rounded-full border border-indigo-200 hover:bg-gray-50">Student Login</router-link>
        </div>
      </header>
  
      <!-- Features -->
      <section class="py-16 bg-gray-50">
          <div class="max-w-6xl mx-auto px-6 grid md:grid-cols-3 gap-8">
              <div class="bg-white p-6 rounded-lg shadow">
                  <h3 class="text-xl font-bold mb-2">For Teachers</h3>
                  <p class="text-gray-600">Create your own academy, manage students, and monetize your skills.</p>
              </div>
              <div class="bg-white p-6 rounded-lg shadow">
                  <h3 class="text-xl font-bold mb-2">Live Classes</h3>
                  <p class="text-gray-600">Seamless Jitsi integration for interactive live sessions.</p>
              </div>
              <div class="bg-white p-6 rounded-lg shadow">
                  <h3 class="text-xl font-bold mb-2">For Students</h3>
                  <p class="text-gray-600">Access quality materials and learn from the best independent tutors.</p>
              </div>
          </div>
      </section>
    </div>
  </template>
