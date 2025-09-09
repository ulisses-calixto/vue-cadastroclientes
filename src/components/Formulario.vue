<template>
  <form @submit.prevent="enviarFormulario">
    <div style="display: flex;  gap: 20px; justify-content: space-between;">
      <div style="flex: 1;">
        <label for="nome">Nome Completo</label>
        <input id="nome" v-model="form.nome" type="text" required>
      </div>
      <div style="flex: 1;">
        <label for="email">E-mail</label>
        <input id="email" v-model="form.email" type="email" required>
      </div>
    </div>
    <div style="display: flex;  gap: 20px; justify-content: space-between;">
      <div style="flex: 1;">
        <label for="telefone">Telefone</label>
        <input id="telefone" v-model="form.telefone" type="text" required>
      </div>
      <div style="flex: 1;">
        <label for="cpf">CPF</label>
        <input id="cpf" v-model="form.cpf" type="text" required>
      </div>
    </div>
    <div>
      <label for="endereco">Endereço</label>
      <input id="endereco" v-model="form.endereco" type="text" required>
    </div>
    <button type="submit">Cadastrar</button>
  </form>
</template>

<script setup>
import { reactive } from 'vue';

const form = reactive({
  nome: '',
  email: '',
  telefone: '',
  endereco: '',
  cpf: ''
});

function enviarFormulario() {
  alert(`Cliente cadastrado:\n${JSON.stringify(form, null, 2)}`);
  form.nome = '';
  form.email = '';
  form.telefone = '';
  form.endereco = '';
  form.cpf = '';
}
</script>

<style scoped>
form {
  padding: 20px;
  border-radius: 8px;
  width: 64rem;
}

div {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 8px;
  box-sizing: border-box;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  margin-top: 15px;
  width: 100%;
  padding: 20px;
  background-color: #003099;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 16px;
}button:hover {
  background-color: #004cd8;
}
</style>