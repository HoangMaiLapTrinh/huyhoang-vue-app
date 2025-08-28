<template>
  <transition name="fade" mode="out-in">
    <router-view />
  </transition>
</template>

<script>
import { RouterView } from 'vue-router'
import Home from './views/Home.vue'
import Resume from './views/Resume.vue'
import Projects from './views/Projects.vue'
import Contact from './views/Contact.vue'

export default {
  components: { Home },
  components: { Resume },
  components: { Projects },
  components: { Contact } 
}
</script>

<style>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>