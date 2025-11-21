<script setup>
import {useCounterStore} from "~/stores/contador.js";

const counter = useCounterStore();

</script>

<template>
  <TitlePage texto="Carros" />

  <div class="py-4">
    <p>Contagem atual:{{conter.count}} </p>

    <button class="bg-blue-500 text-white rounded-lg py-1 px-2" @click="counter.increment()">Incrementar</button>
    <button class="bg-blue-500 text-white rounded-lg py-1 px-2 ms-2" @click="counter.decrement()">Decrementar</button>

  </div>


</template>
<script setup lang="ts">
</script>