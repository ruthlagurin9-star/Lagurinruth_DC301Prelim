<script setup>
import { ref } from 'vue'

const borrowedBooks = ref(0)

const borrowBook = () => {
    borrowedBooks.value++
}

const returnBook = () => {
    if (borrowedBooks.value > 0) {
        borrowedBooks.value--
    }
}
</script>


<template>
    <div class="card">
        <h2>Borrowed Books Counter</h2>
        <p>{{ borrowBooks }}</p>
        <button @click="borrowBook">Borrow</button>
        <button @click="borrowReturn">Return</button>
    </div>

</template>

<style scoped>
button{
margin:10px;
padding:8px 15px;
}
</style>