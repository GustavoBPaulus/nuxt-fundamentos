<script setup>
  const route = useRoute();
</script>

<template>
  <div>
    <h1>Essa é a página de detalhes da moto: {{ route.params.id }}</h1>
  </div>
</template>

<style scoped>

</style>