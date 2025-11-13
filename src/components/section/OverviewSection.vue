<script setup></script>

<template>
  <section id="overview" class="px-20 py-20">
    <div class="text-center">
      <h1 class="font-bold text-primary text-4xl mb-2">Tentang</h1>
      <p class="text-gray text-base">Sekilas tentang MUSE</p>
    </div>
    <div class="flex gap-10 max-w-5xl mx-auto mt-8">
      <div class="gambar">
        <img src="/Hero.jpg" alt="tentang" class="rounded-xl w-200" />
      </div>
      <div class="max-w-xl">
        <h2 class="text-primary font-bold text-2xl mb-3">MUSE</h2>
        <p class="mb-4">
          Lorem ipsum dolor sit, amet consectetur adipisicing elit. Voluptatibus
          tempore pariatur blanditiis esse eligendi voluptates quas, corporis
          architecto ducimus id, minima in. Ratione tempora laboriosam et modi
          sequi ipsa eveniet alias dolore dolores reiciendis illo sint quidem,
          voluptate eaque aliquam laudantium quis beatae enim maxime suscipit
          neque iusto repellendus maiores?
        </p>
        <RouterLink to="/kontak">
          <button
            class="cta cursor-pointer bg-primary text-white px-6 py-2.5 rounded-md hover:text-primary hover:bg-white hover:-translate-x-0.5 hover:-translate-y-0.5 hover:shadow-[8px_8px_0_#ff8718] transition-all duration-300"
          >
            Hubungi Kami
          </button>
        </RouterLink>
      </div>
    </div>
  </section>
</template>
