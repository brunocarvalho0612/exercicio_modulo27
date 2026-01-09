<script setup>
import { ref, computed } from 'vue'
import InputNumero from './InputNumero.vue'
import SeletorOperacao from './SeletorOperacao.vue'
import Resultado from './Resultado.vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  const n1 = Number(numero1.value)
  const n2 = Number(numero2.value)

  switch (operacao.value) {
    case '+': return n1 + n2
    case '-': return n1 - n2
    case '*': return n1 * n2
    case '/': return n2 !== 0 ? n1 / n2 : 'Erro (divisão por zero)'
    default: return 0
  }
})
</script>

<template>
  <div class="container mt-5">
    <div class="card p-4 shadow-sm">
      <h2 class="mb-4 text-center">Calculadora Aritmética</h2>

      <div class="row g-3">
        <div class="col-md-4">
          <InputNumero
            v-model="numero1"
            placeholder="Primeiro número"
          />
        </div>

        <div class="col-md-4">
          <SeletorOperacao v-model="operacao" />
        </div>

        <div class="col-md-4">
          <InputNumero
            v-model="numero2"
            placeholder="Segundo número"
          />
        </div>
      </div>

      <hr />

      <Resultado :valor="resultado" />
    </div>
  </div>
</template>
