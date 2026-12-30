<script setup lang="ts">
import type { BookSummary } from "../types";
import { RouterLink } from "vue-router";

defineProps<{ book: BookSummary }>();
</script>

<template>
  <article class="card">
    <img :src="book.coverUrl" alt="" class="cover" loading="lazy" width="120" height="180" />
    <div class="card-body">
      <h2 class="card-title">
        <RouterLink :to="`/books/${book.id}`">
          {{ book.title }}
        </RouterLink>
      </h2>
      <p class="muted">{{ book.author.name }} · {{ book.year }}</p>
      <p class="tag">{{ book.genre }}</p>
    </div>
  </article>
</template>
