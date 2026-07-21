<script setup>

import StudentInfo from './components/StudentInfo.vue'
import Counter from './components/Counter.vue'
import BookList from './components/BookList.vue'
import Membership from './components/Membership.vue'

</script>

<template>
  <div>
    <h1>Library Management System</h1>
    <StudentInfo />
    <div class="image">
<img src="https://www.slideshare.net/slideshow/library-management-system-1-1pptx/258147868" alt="Library">

</div>

<Counter />
<BookList />
<Membership />

</div>
</template>

<style>

body{
font-family:Arial, Helvetica, sans-serif;
background:#f4f4f4;
}

h1{
text-align:center;
}

.image{
text-align:center;
margin:20px;
}

.image img{
width:350px;
border-radius:10px;
}

</style>