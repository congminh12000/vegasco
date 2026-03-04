<script setup lang="ts">
import NuxtUiProseIcon from '@nuxt/ui/runtime/components/prose/Icon.vue'

defineOptions({
  inheritAttrs: false
})

const props = defineProps<{
  name: string
}>()
</script>

<template>
  <NuxtUiProseIcon
    v-bind="$attrs"
    :name="props.name"
  />
</template>
