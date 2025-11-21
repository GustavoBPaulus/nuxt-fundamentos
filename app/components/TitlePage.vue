<script setup>
defineProps({
  texto: {
    type: String,
    required: true
  }
})

</script>

<template>
  <div>
    <h1>Essa é a página de {{texto}}</h1>
  </div>
</template>

<style scoped>

</style>