<script setup lang="ts">
import NuxtUiProseKbd from '@nuxt/ui/runtime/components/prose/Kbd.vue'

defineOptions({
  inheritAttrs: false
})

const props = defineProps<{
  value: string
}>()
</script>

<template>
  <NuxtUiProseKbd
    v-bind="$attrs"
    :value="props.value"
  />
</template>
