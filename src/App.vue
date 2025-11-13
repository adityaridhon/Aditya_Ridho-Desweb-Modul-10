<script setup>
import { RouterView } from "vue-router";
import Navbar from "./components/ui/Navbar.vue";
import Footer from "./components/section/Footer.vue";
</script>

<template>
  <Navbar />
  <RouterView />
  <Footer />
</template>

<style scoped></style>
