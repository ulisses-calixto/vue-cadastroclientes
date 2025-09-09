<script setup>
import Formulario from './components/Formulario.vue';
</script>

<template>
  <main>
    <h1>Formulário p/ Cadastro de Clientes</h1>

    <section>
      <Formulario />
    </section>
  </main>
</template>

<style scoped>
  h1 {
    font-weight: bold;
    text-align: center;
    margin-top: 20px;
    color: #ffffff;
  }

  main {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 80vh;
  }
</style>
