<script setup lang="ts">
import { Button } from "@components-library/components";
</script>

<template>
  <h1>Components Library</h1>
  <p>This is a library of components that can be used in your projects.</p>
  <h2>Button</h2>
  <Button label="Click me" @click="() => console.log('clicked')" />
</template>
