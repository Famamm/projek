<script lang="ts" setup>
const includeFiles = ref(true)
const isInputEnabled = ref(false)
</script>

<template>
  <VRow>
    <VCol
      sm="1"
      cols="2"
    >
      <VCheckbox
        :id="useId()"
        v-model="includeFiles"
      />
    </VCol>

    <VCol
      sm="11"
      cols="10"
    >
      <VTextField
        :id="useId()"
        label="Include files"
        placeholder="Placeholder Text"
      />
    </VCol>
  </VRow>

  <VRow>
    <VCol
      cols="2"
      sm="1"
    >
      <VCheckbox
        :id="useId()"
        v-model="isInputEnabled"
      />
    </VCol>

    <VCol
      cols="10"
      sm="11"
    >
      <VTextField
        :id="useId()"
        :disabled="!isInputEnabled"
        label="I only work if you check the box"
        placeholder="Placeholder Text"
      />
    </VCol>
  </VRow>
</template>
