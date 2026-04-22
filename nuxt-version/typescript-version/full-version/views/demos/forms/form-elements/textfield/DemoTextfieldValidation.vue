<script lang="ts" setup>
const email = ref('')
</script>

<template>
  <VForm>
    <VTextField
      :id="useId()"
      v-model="email"
      :rules="[requiredValidator, emailValidator]"
      placeholder="johnedoe@email.com"
      label="E-mail"
    />
  </VForm>
</template>
