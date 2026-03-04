<script setup lang="ts">
defineOptions({
  inheritAttrs: false
})

const props = defineProps<{
  light: string
  dark: string
}>()
</script>

<template>
  <UColorModeImage
    v-bind="$attrs"
    :light="props.light"
    :dark="props.dark"
  >
    <template
      v-for="(_, slotName) in $slots"
      :key="slotName"
      #[slotName]="slotProps"
    >
      <slot :name="slotName" v-bind="slotProps ?? {}" />
    </template>
  </UColorModeImage>
</template>
