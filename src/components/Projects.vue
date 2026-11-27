<script setup>

import ProjectCard from './ProjectCard.vue'

const projects = [

    {
        id: 1,
        title: "Hochschulprojekt",
        image: import.meta.env.BASE_URL + "/images/academic.png",
        text: "Ein Projekt aus meinem Studium.",
        description: "Ein interaktiver Jahreskalender mit Jahresauswahl und Anzeige von Feiertagen. Dabei habe ich die dynamische Darstellung von Kalenderdaten mit JavaScript geübt.",
        link: "https://kh-ranm.github.io/Academic-Projekt/"
    },

    {
        id: 2,
        title: "Tic-Tac-Toe",
        image: import.meta.env.BASE_URL + "/images/tic-tac-toe.png",
        text: "Ein Spiel für zwei Personen, erstellt mit HTML, CSS und JavaScript.",
        description: "Ein interaktives Tic-Tac-Toe-Spiel für zwei Personen. Dabei habe ich DOM-Manipulation, Event Listener und Spiellogik mit JavaScript geübt.",
        link: "https://kh-ranm.github.io/tic-tac-toe/"
    },

    {
        id: 3,
        title: "To-do-App",
        image: import.meta.env.BASE_URL + "/images/todo.png",
        text: "Eine kleine App zur Verwaltung täglicher Aufgaben.",
        description: "Eine interaktive To-do-App zum Hinzufügen, Abhaken und Löschen von Aufgaben. Dabei habe ich den Umgang mit JavaScript und DOM-Manipulation geübt.",
        link: "https://kh-ranm.github.io/todo-app/"
    },

    {
        id: 4,
        title: "Mondrian in CSS",
        image: import.meta.env.BASE_URL + "/images/mondrian.png",
        text: "Eine Kunstkomposition mit HTML und CSS Grid.",
        description: "Dabei habe ich CSS Grid, Farben, Abstände und die Positionierung von Elementen geübt.",
        link: "https://kh-ranm.github.io/mondrian-css-art/"
      
    }

]

</script>

<template>

    <section class="projekt" id="projects">

        <h2>Meine Projekte</h2>

        <ProjectCard
            v-for="project in projects"
            :key="project.id"
            :project="project"
        />

    </section>

</template>