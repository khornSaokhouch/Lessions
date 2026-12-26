# Advanced 02: Final Project — Responsive Landing Page

Combine Flexbox, Grid, responsive breakpoints, hover states, and typography into a modern **Landing Page**:

```html
<div class="min-h-screen bg-gray-50 text-gray-900">
  <!-- Navbar -->
  <header class="bg-white border-b">
    <div class="max-w-5xl mx-auto px-6 py-4 flex items-center justify-between">
      <span class="text-xl font-bold text-blue-600">StudyHub</span>
      <a href="#features" class="text-sm font-medium hover:text-blue-600">Features</a>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="max-w-5xl mx-auto px-6 py-20 text-center">
    <h1 class="text-4xl md:text-5xl font-extrabold tracking-tight">
      Learn Modern Web Development
    </h1>
    <p class="mt-4 text-lg text-gray-600 max-w-2xl mx-auto">
      Step-by-step lessons in English and Khmer to take you from zero to your first real project.
    </p>
    <div class="mt-8 flex justify-center gap-4">
      <a href="#" class="rounded-lg bg-blue-600 px-6 py-3 font-medium text-white hover:bg-blue-700 transition">
        Start Learning
      </a>
    </div>
  </section>

  <!-- Features Grid -->
  <section id="features" class="max-w-5xl mx-auto px-6 pb-20 grid grid-cols-1 md:grid-cols-3 gap-6">
    <div class="rounded-xl border bg-white p-6 shadow-sm">
      <h3 class="font-bold text-lg">Beginner Friendly</h3>
      <p class="mt-2 text-sm text-gray-600">Clear examples with zero confusing jargon.</p>
    </div>
    <div class="rounded-xl border bg-white p-6 shadow-sm">
      <h3 class="font-bold text-lg">Real Projects</h3>
      <p class="mt-2 text-sm text-gray-600">Build apps you can put in your portfolio.</p>
    </div>
    <div class="rounded-xl border bg-white p-6 shadow-sm">
      <h3 class="font-bold text-lg">Bilingual</h3>
      <p class="mt-2 text-sm text-gray-600">Available in both English and Khmer.</p>
    </div>
  </section>
</div>
```
