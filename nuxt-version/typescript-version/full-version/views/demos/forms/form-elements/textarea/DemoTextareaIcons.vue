<template>
  <VRow>
    <VCol cols="12">
      <VTextarea
        :id="useId()"
        label="Prepend-icon"
        rows="1"
        placeholder="Placeholder Text"
        prepend-icon="ri-chat-2-line"
      />
    </VCol>

    <VCol cols="12">
      <VTextarea
        :id="useId()"
        append-icon="ri-chat-2-line"
        placeholder="Placeholder Text"
        label="Append-icon"
        rows="1"
      />
    </VCol>

    <VCol cols="12">
      <VTextarea
        :id="useId()"
        prepend-inner-icon="ri-chat-2-line"
        label="Prepend-inner-icon"
        placeholder="Placeholder Text"
        rows="1"
      />
    </VCol>

    <VCol cols="12">
      <VTextarea
        :id="useId()"
        append-inner-icon="ri-chat-2-line"
        label="Append-inner-icon"
        placeholder="Placeholder Text"
        rows="1"
      />
    </VCol>
  </VRow>
</template>
