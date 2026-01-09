<script setup>
defineProps({
  modelValue: {
    type: Number,
    required: true
  },
  placeholder: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue'])

function atualizarValor(event) {
  emit('update:modelValue', Number(event.target.value))
}
</script>

<template>
  <input
    type="number"
    class="form-control"
    :placeholder="placeholder"
    :value="modelValue"
    @input="atualizarValor"
  />
</template>
