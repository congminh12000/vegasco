<script setup lang="ts">
const rocketIconSrc = 'https://www.figma.com/api/mcp/asset/708c0129-f79e-4a91-b2f0-0d88c6ff38a4'
</script>

<template>
  <LayoutContainer
    as="section"
    class="grid gap-8 px-4 py-16 sm:px-6 lg:gap-24 lg:px-8 lg:py-32"
    data-node-id="5517:1397"
  >
    <div class="grid gap-4 text-center" data-node-id="5517:1398">
      <div class="flex justify-center" data-node-id="5517:1399">
        <UBadge
          color="secondary"
          variant="soft"
          size="xs"
          class="rounded-full border border-secondary/25 px-2 py-1 text-center text-secondary"
        >
          Vegasco
        </UBadge>
      </div>

      <div class="grid gap-10" data-node-id="5517:1400">
        <div class="grid gap-6 text-center" data-node-id="5517:1401">
          <h1
            class="mx-auto max-w-6xl text-balance text-5xl font-bold leading-none tracking-tight text-highlighted sm:text-6xl lg:text-[4.5rem] lg:leading-[4.5rem]"
            data-node-id="5517:1402"
          >
            Trung tâm đào tạo, huấn luyện doanh nghiệp và cung cấp nhân sự Logistics thực chiến.
          </h1>

          <p
            class="mx-auto max-w-4xl text-balance text-lg leading-8 text-muted lg:text-xl lg:leading-8"
            data-node-id="5517:1403"
          >
            Đào tạo, Huấn Luyện, Tư Vấn và Cung Cấp Nhân Sự Công Ty Logistics.
          </p>
        </div>

        <div class="flex flex-wrap items-center justify-center gap-4" data-node-id="5517:1404">
          <ElementButton
            color="secondary"
            to="#forms"
            class="shadow-sm shadow-secondary/20"
            data-node-id="5517:1405"
          >
            Đăng ký khóa học

            <template #trailing>
              <img
                :src="rocketIconSrc"
                alt=""
                aria-hidden="true"
                class="size-5 shrink-0"
              >
            </template>
          </ElementButton>

          <ElementButton
            color="neutral"
            variant="outline"
            to="#content"
            data-node-id="5517:1406"
          >
            Tư vấn doanh nghiệp
          </ElementButton>
        </div>
      </div>
    </div>

    <div
      class="min-h-[20rem] w-full rounded-lg border border-dashed border-accented bg-elevated/35 sm:min-h-[28rem] lg:min-h-[45.5rem]"
      aria-hidden="true"
      data-node-id="1714:55358"
    />
  </LayoutContainer>
</template>
