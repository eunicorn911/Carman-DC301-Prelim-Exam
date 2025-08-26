<template>
    <div>
      <h2>Movie List</h2>
  
      <ul>
        <li 
          v-for="movie in movies" 
          :key="movie.title"
          :class="{ 'top-rated': movie.rating >= 8, 'average-rated': movie.rating < 8 }"
        >
          {{ movie.title }}
          <span v-if="showRatings"> - {{ toStars(movie.rating) }}</span>
        </li>
      </ul>
  
      <p>Average Rating: {{ averageRating }}</p>
  
      <button @click="showRatings = !showRatings">
        Toggle Ratings
      </button>
    </div>
  </template>
  
  <script setup>
  import { ref, computed } from "vue";
  import { toStars } from "../Util.js"; 
  const showRatings = ref(true);
  
  const movies = ref([
    { title: "Batman", rating: 9 },
    { title: "Iron Man", rating: 8 },
    { title: "Enteng Kabisote", rating: 7 },
    { title: "Darna", rating: 10 }
  ]);
  
  const averageRating = computed(() => {
    let sum = movies.value.reduce((acc, m) => acc + m.rating, 0);
    return (sum / movies.value.length).toFixed(1);
  });
  </script>
  
  <style>
  .top-rated {
    color: gold;
    font-weight: bold;
  }
  .average-rated {
    color: gray;
  }
  </style>
  