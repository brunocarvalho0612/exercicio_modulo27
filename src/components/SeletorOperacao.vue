<script setup>
defineProps({
  modelValue: {
    type: String,
    required: true
  }
})

const emit = defineEmits(['update:modelValue'])

function atualizarOperacao(event) {
  emit('update:modelValue', event.target.value)
}
</script>

<template>
  <select
    class="form-select"
    :value="modelValue"
    @change="atualizarOperacao"
  >
    <option value="+">Soma (+)</option>
    <option value="-">Subtração (-)</option>
    <option value="*">Multiplicação (×)</option>
    <option value="/">Divisão (÷)</option>
  </select>
</template>
