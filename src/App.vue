<script setup>
import Header from './components/Header.vue';
import HowWork from './components/HowWork.vue';
import Nav from './components/Nav.vue';
import PlatformOffers from './components/PlatformOffers.vue';
import Questions from './components/Questions.vue';
import SupportedExchanges from './components/SupportedExchanges.vue';
import Tariffs from './components/Tariffs.vue';
import UserReviews from './components/UserReviews.vue';
</script>

<template>
  <Nav />
  <Header />
  <PlatformOffers />
  <HowWork />
  <SupportedExchanges />
  <Tariffs />
  <UserReviews />
  <Questions />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}

.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}

.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>
