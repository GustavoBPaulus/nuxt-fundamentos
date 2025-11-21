<script>

</script>

<template>
  <div>
    <nav>
      <NuxtLink to="/">Home</NuxtLink>
      <NuxtLink to="/carros">Carros</NuxtLink>
      <nuxt-link to="/motos">Motos</nuxt-link>
    </nav>
    <slot/>
  </div>
</template>

<style>
nav {
  display: flex;
  gap: 1rem;
  margin-bottom: 20px;
}
a {
  color: #216430;
}
.router-link-active {
  color: #5cc975;
}
</style>;