<template>
  <div>
    <VCard
      title="Location Name"
      class="mb-6"
    >
      <VCardText>
        <VTextField
          :id="useId()"
          label="Location Name"
          placeholder="Empire Hub"
        />
        <div class="my-4">
          <VCheckbox
            :id="useId()"
            label="Fulfil online orders from this location"
          />
        </div>
        <VAlert
          color="info"
          variant="tonal"
        >
          <template #prepend>
            <VAvatar
              size="28"
              icon="ri-information-line"
              variant="elevated"
              color="info"
              rounded
            />
          </template>
          <VAlertTitle class="mb-0">
            This is your default location. To change whether you fulfill online orders from this location, select another default location first.
          </VAlertTitle>
        </VAlert>
      </VCardText>
    </VCard>

    <VCard title="Address">
      <VCardText>
        <VRow>
          <VCol cols="12">
            <VSelect
              :id="useId()"
              label="Country/religion"
              placeholder="Select Country"
              :items="['United States', 'UK', 'Canada']"
            />
          </VCol>

          <VCol
            cols="12"
            md="4"
          >
            <VTextField
              :id="useId()"
              label="Address"
              placeholder="123 , New Street"
            />
          </VCol>

          <VCol
            cols="12"
            md="4"
          >
            <VTextField
              :id="useId()"
              label="Apartment, suite, etc."
              placeholder="Empire Heights"
            />
          </VCol>

          <VCol
            cols="12"
            md="4"
          >
            <VTextField
              :id="useId()"
              label="Phone"
              placeholder="+1 (234) 456-7890"
            />
          </VCol>

          <VCol
            cols="12"
            md="4"
          >
            <VTextField
              :id="useId()"
              label="City"
              placeholder="New York"
            />
          </VCol>

          <VCol
            cols="12"
            md="4"
          >
            <VTextField
              :id="useId()"
              label="State"
              placeholder="NY"
            />
          </VCol>

          <VCol
            cols="12"
            md="4"
          >
            <VTextField
              :id="useId()"
              label="PIN code"
              placeholder="123897"
            />
          </VCol>
        </VRow>
      </VCardText>
    </VCard>

    <div class="d-flex justify-end gap-x-4 mt-6">
      <VBtn
        color="secondary"
        variant="outlined"
      >
        Discard
      </VBtn>
      <VBtn>Save Changes</VBtn>
    </div>
  </div>
</template>
