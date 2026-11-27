<script setup>

defineProps({
    project: Object  //
})

</script>

<template>

    <div class="project-card"> <!-- صندوق المشروع -->
<!-- جلب مسار الصورة واسمها -->
        <img :src="project.image" 
             :alt="project.title">
 <!-- جلب عنوان المشروع -->
        <h3>{{ project.title }}</h3>
 <!-- جلب النص القصير -->
        <p>{{ project.text }}</p>
 <!-- جلب رابط المشروع -->
        <div class="project-links">

            <a :href="project.link">
                Projekt ansehen →
            </a>

            <details>

                <summary>Beschreibung</summary>
<!-- جلب الوصف التفصيلي -->
                <p>{{ project.description }}</p>

            </details>

        </div>

    </div>

</template>