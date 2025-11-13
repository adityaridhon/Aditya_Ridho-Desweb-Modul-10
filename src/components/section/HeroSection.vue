<script setup></script>

<template>
  <section id="hero" class="min-h-screen flex items-center justify-center">
    <div class="gambar relative">
      <div class="timpa absolute inset-0 bg-black/60">
        <div
          class="h-full flex flex-col items-center justify-center text-center text-white px-4"
        >
          <h1 class="text-5xl font-bold mb-4 font-title">
            Selamat Datang di <span>MUSE</span>
          </h1>
          <p class="text-lg mb-8">
            Abadikan momen berharga Anda dengan layanan musik kami.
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
    </div>
  </section>
</template>

<style scoped>
.gambar {
  background-image: url("/Hero.jpg");
  background-size: cover;
  background-position: center;
  width: 100%;
  height: 100vh;
}
</style>
