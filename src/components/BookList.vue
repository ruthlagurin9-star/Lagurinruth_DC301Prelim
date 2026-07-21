<script setup>

const books = [
"Harry Potter",
"The Hobbit",
"Clean Code",
"Atomic Habits",
"The Alchemist"
]

</script>
<template>
    <div class="card">
        <h2>Borrowed Books</h2>
        <ul>
            <li v-for="book in books" :key="book"></li>
        </ul>

    </div>
</template>

<style scoped>
.card{
margin:20px;
}
</style>