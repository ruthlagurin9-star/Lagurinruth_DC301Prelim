<script setup>

const isActive = true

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
        <h2>Membership Status</h2>
        <p>
            Status: {{ isActive ? 'Active' : 'Expired' }}
        </p>
        <p>
            Classification: {{ books.length >= 5 ? 'Premium Member' : 'Regular Member' }}
        </p>
    </div>
</template>