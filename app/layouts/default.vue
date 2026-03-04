<template>
  <LayoutTheme>
    <div class="min-h-screen bg-default">
      <LayoutHeader />
      <LayoutMain>
        <slot />
      </LayoutMain>
      <LayoutFooter />
    </div>
  </LayoutTheme>
</template>
