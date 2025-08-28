<template>
  <div>
    <DefaultLayout>
          <Header />
          <About />
    </DefaultLayout>
  </div>
</template>

<script>
import Navbar from '../components/Navbar.vue'
import Header from '../components/Header.vue'
import About from '../components/About.vue'
import Projects from '../components/Projects.vue'
import Contact from '../components/Contact.vue'
import Footer from '../components/Footer.vue'
import DefaultLayout from '../layouts/DefaultLayout.vue'
export default {
  components: {
    Navbar,
    Header,
    About,
    Projects,
    Contact,
    Footer,
    DefaultLayout
  }
}
</script>