<script setup>

const skills = [
    "HTML & CSS",
    "JavaScript im Aufbau",
    "Figma",
    "Git & GitHub",
    "Vue.js – Grundkenntnisse"
]
</script>

<template>

    <section class="skill">
        <div class="skills">

            <p class="bold">
                Mein kreatives Werkzeugset
            </p>

            <p v-for="skill in skills" :key="skill">
                {{ skill }}
            </p>

        </div>
    </section>

</template>