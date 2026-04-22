<script setup lang="ts">
import type { PropertyDetails } from './types'
import type { CustomInputContent } from '@core/types'

const props = defineProps<{
  formData: PropertyDetails
}>()

const emit = defineEmits<{
  (e: 'update:formData', value: PropertyDetails): void
}>()

const radioContent: CustomInputContent[] = [
  {
    title: 'Sell the property',
    desc: 'Post your property for sale. Unlimited free listing.',
    icon: 'ri-money-dollar-circle-line',
    value: 'sell',
  },
  {
    title: 'Rent the property',
    desc: 'Post your property for rent. Unlimited free listing.',
    icon: 'ri-home-6-line',
    value: 'rent',
  },
]

const formData = ref<PropertyDetails>(props.formData)

watch(formData, () => {
  emit('update:formData', formData.value)
})
</script>

<template>
  <VForm>
    <VRow>
      <VCol cols="12">
        <!-- 👉 Property Deal Type  -->
        <CustomRadiosWithIcon
          v-model:selected-radio="formData.propertyDealType"
          :radio-content="radioContent"
          :grid-column="{ cols: '12', sm: '6' }"
        />
      </VCol>

      <VCol
        cols="12"
        sm="6"
      >
        <!-- 👉 Property Type -->
        <VSelect
          :id="useId()"
          v-model="formData.propertyType"
          label="Property type"
          placeholder="Select Property Type"
          :items="['Residential', 'Commercial']"
        />
      </VCol>

      <VCol
        cols="12"
        sm="6"
      >
        <!-- 👉 Zip Code -->
        <VTextField
          :id="useId()"
          v-model="formData.zipCode"
          label="Zip Code"
          type="number"
          placeholder="123456"
        />
      </VCol>

      <VCol
        cols="12"
        sm="6"
      >
        <!-- 👉 Country -->
        <VSelect
          :id="useId()"
          v-model="formData.country"
          label="Country"
          placeholder="Select country"
          :items="['India', 'UK', 'USA', 'AUS', 'Germany']"
        />
      </VCol>

      <VCol
        cols="12"
        sm="6"
      >
        <!-- 👉 State -->
        <VTextField
          :id="useId()"
          v-model="formData.state"
          label="State"
          placeholder="California"
        />
      </VCol>

      <VCol
        cols="12"
        sm="6"
      >
        <!-- 👉 City -->
        <VTextField
          :id="useId()"
          v-model="formData.city"
          label="City"
          placeholder="Los Angeles"
        />
      </VCol>

      <VCol
        cols="12"
        sm="6"
      >
        <!-- 👉 Landmark -->
        <VTextField
          :id="useId()"
          v-model="formData.landmark"
          label="Landmark"
          placeholder="Near to bus stop"
        />
      </VCol>

      <VCol>
        <!-- 👉 Address -->
        <VTextarea
          :id="useId()"
          v-model="formData.address"
          label="Address"
          placeholder="112, 1st Cross, 1st Stage, 1st Phase, BTM Layout, Bangalore - 560068"
        />
      </VCol>
    </VRow>
  </VForm>
</template>
