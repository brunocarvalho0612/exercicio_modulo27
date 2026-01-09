<script setup>
defineProps({
  valor: {
    type: [Number, String],
    required: true
  }
})
</script>

<template>
  <h4 class="text-center">
    Resultado:
    <span class="fw-bold">{{ valor }}</span>
  </h4>
</template>
