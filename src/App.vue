<template>
  <div id="app">
    <Header />
    <Main />
    <Footer />
  </div>
</template>

<script setup>
import Footer from "./components/Footer.vue";
import Header from "./components/Header.vue";
import Main from "./components/Main.vue";
</script>

<style>
#app {
  font-family: "Poppins", sans-serif;
  color: #333;
  background-color: #f7f8fa;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}
</style>
