<script setup lang="ts">
defineProps<{ label: string; onClick: () => void }>();
</script>

<template>
  <button class="button" @click="onClick">
    {{ label }}
  </button>
</template>

<style scoped>
.button {
  background-color: blue;
  color: white;
  padding: 10px 20px;
  border-radius: 5px;
}
</style>
