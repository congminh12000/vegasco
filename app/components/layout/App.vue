<template>
  <UApp :toaster="{ position: 'top-right' }" :tooltip="{ delayDuration: 120 }">
    <NuxtRouteAnnouncer />
    <slot />
  </UApp>
</template>
