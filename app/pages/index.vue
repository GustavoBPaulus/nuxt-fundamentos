<script setup>
  import {useCounterStore} from "~/stores/contador.js";

  const counter = useCounterStore();
  const newMessage = ref('');

  const atualizarMensagem = () => {
    counter.updateMessage(newMessage.value);
    newMessage.value = '';
  };

</script>

<template>

  <TitlePage texto="Home" />
  <Card>
    <ul class = "bg-red-500 mt-8">
      <li>
        <Icon name="material-symbols:car-gear-outline" />
        <NuxtLink to="/carros">Carros</NuxtLink></li>
      <li><NuxtLink to="/motos">Motos</NuxtLink></li>
      <li><NuxtLink to="/login">Login</NuxtLink></li>
    </ul>
  </Card>
<div class="py-4">
  <p>Contagem atual:{{counter.count}} </p>
  <p>Contagem dobrada: {{counter.doubleCount}}</p>

  <button class="bg-blue-500 text-white rounded-lg py-1 px-2" @click="counter.increment()">Incrementar</button>
  <button class="bg-blue-500 text-white rounded-lg py-1 px-2 ms-2" @click="counter.decrement()">Decrementar</button>

</div>
<div class="py-4">
  <p>A mensagem é: {{counter.message}}</p>
  <p>A mensagem possuí {{counter.messageLength}} caracteres</p>
  <input type="text" v-model="newMessage" class="border border-black"/>
  <button @click="atualizarMensagem" class="bg-blue-500 text-white rounded-lg py-1 px-2 mt-4">Atualizar Mensagem</button>

</div>
 <div class="mb-80"></div>

</template>


<style>
*{
  font-family: 'Roboto';
}
</style>

