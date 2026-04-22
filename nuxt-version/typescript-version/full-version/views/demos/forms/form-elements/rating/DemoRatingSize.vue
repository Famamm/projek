<script lang="ts" setup>
const rating = ref(4)
</script>

<template>
  <div class="d-flex flex-column">
    <ClientOnly>
      <VRating
        v-model="rating"
        size="x-small"
      />

      <ClientOnly>
        <VRating
          v-model="rating"
          size="small"
        />

        <ClientOnly>
          <VRating v-model="rating" />

          <ClientOnly>
            <VRating
              v-model="rating"
              size="large"
            />

            <ClientOnly>
              <VRating
                v-model="rating"
                size="x-large"
              />
            </clientonly>
          </clientonly>
        </clientonly>
      </clientonly>
    </clientonly>
  </div>
</template>
