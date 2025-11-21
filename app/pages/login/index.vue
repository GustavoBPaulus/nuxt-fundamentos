<script setup>
  definePageMeta({
    layout: 'login'
  })
</script>

<template>
  <div>
    <TitlePage texto="Login" />
    <form>
      <div>
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required />
      </div>
      <div>
        <label for="password">Senha</label>
        <input type="password" id="password" name="password" required />
      </div>
      <button type="submit">Entrar</button>

    </form>
  </div>

</template>

<style scoped>

</style>