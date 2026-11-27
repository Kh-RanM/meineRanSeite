<script setup>

import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Skills from './components/Skills.vue'
import About from './components/About.vue'
import Footer from './components/Footer.vue'
import Projects from './components/Projects.vue'

</script>

<template>
<!-- 1. Navigation -->
    <Navbar />
    <main>
<!--2.Hero Section -->
        <Hero />

<!-- 3. Skills -->
        <Skills />

<!-- 4. Über mich -->
        <About />
       
        <!-- 5. Projekte -->
            <Projects />

    </main>


    <!-- 6. Kontakt -->
        <Footer />

</template>