<script setup>
const items = [
  'Foo',
  'Bar',
  'Fizz',
  'Buzz',
]
</script>

<template>
  <VSelect
    :id="useId()"
    :items="items"
    label="Standard"
    placeholder="Select Item"
    eager
  />
</template>
