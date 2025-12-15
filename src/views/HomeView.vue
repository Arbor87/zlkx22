<template>
  <div class="w-full min-h-[100vh] flex flex-col justify-center gap-8">
    <div class="slogan-area self-center">
      <slogan-area></slogan-area>
    </div>
    <div class="count-area self-center">
      <count-area></count-area>
    </div>
    <div class="todo-area self-center">
      <todo-list></todo-list>
    </div>
  </div>
</template>

<script setup lang="ts">
import SloganArea from "@/components/SloganArea.vue";
import CountArea from "@/components/CountArea.vue";
import TodoList from "@/components/TodoList.vue";
</script>

<style scoped></style>
