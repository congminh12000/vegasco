<script setup lang="ts">
import type { CalendarProps } from '@nuxt/ui'
import { CalendarDate } from '@internationalized/date'

const toast = useToast()

useHead({
  title: 'Vegasco Frontend',
  meta: [
    {
      name: 'description',
      content: 'Nuxt UI-ready frontend with theme tokens, layout primitives and reusable element components.'
    }
  ]
})

const modules = [
  {
    title: 'Nuxt UI',
    description: 'UApp, semantic colors, component tokens and Tailwind CSS-first theming are wired in.',
    icon: 'i-lucide-panels-top-left',
    color: 'primary' as const
  },
  {
    title: 'Nuxt Icon',
    description: 'Iconify support is installed with the Lucide collection available locally.',
    icon: 'i-lucide-smile',
    color: 'secondary' as const
  },
  {
    title: 'Nuxt Fonts',
    description: 'Font tokens are declared in CSS so fonts can be optimized automatically.',
    icon: 'i-lucide-type',
    color: 'info' as const
  },
  {
    title: 'Color Mode',
    description: 'System-aware light and dark mode is enabled with a built-in mode switcher.',
    icon: 'i-lucide-sun-moon',
    color: 'warning' as const
  },
  {
    title: 'Nuxt Content',
    description: 'Content module is installed after Nuxt UI and markdown scanning is configured.',
    icon: 'i-lucide-file-text',
    color: 'success' as const
  }
]

const releaseBannerActions = [
  { label: 'View docs', color: 'neutral' as const, variant: 'ghost' as const, to: 'https://ui.nuxt.com/docs/components', target: '_blank' },
  { label: 'Open repo', color: 'neutral' as const, variant: 'link' as const, to: 'https://github.com/nuxt/ui', target: '_blank' }
]

const alertActions = [
  { label: 'Review tokens', color: 'primary' as const, variant: 'solid' as const, icon: 'i-lucide-swatch-book' },
  { label: 'Inspect content', color: 'neutral' as const, variant: 'ghost' as const, icon: 'i-lucide-file-search' }
]

const team = [
  { src: 'https://github.com/benjamincanac.png', alt: 'Benjamin Canac' },
  { src: 'https://github.com/romhml.png', alt: 'Romain Hamel' },
  { src: 'https://github.com/noook.png', alt: 'Neil Richter' }
]

const selectedDate = shallowRef<CalendarDate | undefined>(new CalendarDate(2026, 3, 4))
const selectedCalendarValue = computed<CalendarProps['modelValue']>(() => selectedDate.value as CalendarProps['modelValue'])
const buildProgress = ref(72)
const showInboxChip = ref(true)
const isElementPanelOpen = ref(true)
const navigationPage = ref(3)
const activeStep = ref('review')
const activeTab = ref('tabs')
const commandSearchTerm = ref('')

const breadcrumbItems = [
  { label: 'Home', to: '/' },
  { label: 'Navigation', to: '/#navigation' },
  { label: 'Components' }
]

const commandGroups = [
  {
    id: 'routes',
    label: 'Jump to',
    items: [
      { label: 'Overview', icon: 'i-lucide-layout-dashboard', suffix: '/#overview', to: '/#overview' },
      { label: 'Elements', icon: 'i-lucide-boxes', suffix: '/#elements', to: '/#elements' },
      { label: 'Navigation', icon: 'i-lucide-navigation', suffix: '/#navigation', to: '/#navigation' }
    ]
  },
  {
    id: 'actions',
    label: 'Actions',
    items: [
      {
        label: 'Reset pagination',
        icon: 'i-lucide-rotate-ccw',
        kbds: ['g', '1'],
        onSelect: () => {
          navigationPage.value = 1
          toast.add({ title: 'Pagination reset', color: 'success', icon: 'i-lucide-check' })
        }
      },
      {
        label: 'Open Nuxt UI docs',
        icon: 'i-lucide-book-open-text',
        suffix: 'ui.nuxt.com',
        target: '_blank',
        to: 'https://ui.nuxt.com/docs/components/navigation-menu'
      }
    ]
  }
]

const footerColumns = [
  {
    label: 'Components',
    children: [
      { label: 'Breadcrumb', to: '/#navigation' },
      { label: 'Navigation Menu', to: '/#navigation' },
      { label: 'Tabs', to: '/#navigation' }
    ]
  },
  {
    label: 'Resources',
    children: [
      { label: 'Nuxt UI Docs', to: 'https://ui.nuxt.com/docs/components', target: '_blank' },
      { label: 'Nuxt Docs', to: 'https://nuxt.com/docs/4.x/getting-started/introduction', target: '_blank' }
    ]
  },
  {
    label: 'Project',
    children: [
      { label: 'Theme tokens', to: '/#theme' },
      { label: 'Layout wrappers', to: '/#content' }
    ]
  }
]

const navigationMenuItems = [
  { label: 'Overview', icon: 'i-lucide-layout-dashboard', to: '/#overview' },
  {
    label: 'Navigation',
    icon: 'i-lucide-navigation',
    children: [
      {
        label: 'Breadcrumb',
        description: 'Hierarchy links for route context.',
        icon: 'i-lucide-waypoints',
        to: '/#navigation'
      },
      {
        label: 'Command palette',
        description: 'Fuzzy search for quick actions.',
        icon: 'i-lucide-command',
        to: '/#navigation'
      }
    ]
  },
  { label: 'Docs', icon: 'i-lucide-book-open', to: 'https://ui.nuxt.com/docs/components/navigation-menu', target: '_blank' }
]

const stepperItems = [
  {
    value: 'audit',
    title: 'Audit',
    description: 'Review the current shell and routes.',
    icon: 'i-lucide-scan-search'
  },
  {
    value: 'build',
    title: 'Build',
    description: 'Wrap Nuxt UI navigation primitives.',
    icon: 'i-lucide-hammer'
  },
  {
    value: 'review',
    title: 'Review',
    description: 'Validate states and interactions.',
    icon: 'i-lucide-badge-check'
  }
]

const tabItems = [
  {
    value: 'tabs',
    label: 'Tabs',
    icon: 'i-lucide-panels-top-left',
    content: 'UTabs is wrapped to keep orientation, variant and slot APIs available.'
  },
  {
    value: 'menu',
    label: 'Menu',
    icon: 'i-lucide-menu',
    content: 'UNavigationMenu supports nested items, tooltips and both horizontal and vertical layouts.'
  },
  {
    value: 'pager',
    label: 'Pagination',
    icon: 'i-lucide-ellipsis',
    content: 'UPagination keeps page state external through v-model:page for list and search screens.'
  }
]

const formComponents = [
  'FormCheckbox',
  'FormCheckboxGroup',
  'FormColorPicker',
  'FormFileUpload',
  'FormForm',
  'FormFormField',
  'FormInput',
  'FormInputDate',
  'FormInputMenu',
  'FormInputNumber',
  'FormInputTags',
  'FormInputTime',
  'FormPinInput',
  'FormRadioGroup',
  'FormSelect',
  'FormSelectMenu',
  'FormSlider',
  'FormSwitch',
  'FormTextarea'
]

function updateSelectedDate(value: CalendarProps['modelValue']) {
  selectedDate.value = value as CalendarDate | undefined
}
</script>

<template>
  <HomeHero />

  <section id="overview" class="grid gap-8">
    <UCard
      class="overflow-hidden rounded-[calc(var(--ui-radius)*6)] border-default bg-default/90 shadow-sm"
      :ui="{ body: 'sm:p-8 lg:p-10' }"
    >
      <div class="grid gap-8 lg:grid-cols-[minmax(0,1fr)_240px] lg:items-start">
        <div class="grid gap-5">
          <div class="flex flex-wrap items-center gap-3">
            <UBadge color="primary" variant="soft">Design System Installed</UBadge>
            <UBadge color="secondary" variant="subtle">Content Ready</UBadge>
            <UBadge color="neutral" variant="outline">Color Mode Enabled</UBadge>
          </div>

          <div class="grid gap-3">
            <h1 class="max-w-3xl text-4xl font-semibold tracking-tight text-highlighted sm:text-5xl">
              Nuxt UI stack is configured on top of the standard Nuxt project.
            </h1>

            <p class="max-w-2xl text-base leading-7 text-toned sm:text-lg">
              The repo now uses Nuxt UI v4 with semantic theme tokens, CSS variables, Nuxt Fonts,
              Nuxt Icon, Nuxt Color Mode and Nuxt Content wired into the app shell.
            </p>
          </div>

          <div class="flex flex-wrap gap-3">
            <UButton icon="i-lucide-swatch-book" color="primary">
              Theme Tokens Active
            </UButton>
            <UButton icon="i-lucide-book-open-text" color="secondary" variant="subtle">
              Content Module Installed
            </UButton>
          </div>
        </div>

        <div class="rounded-[calc(var(--ui-radius)*5)] border border-default bg-muted p-4">
          <p class="text-sm font-medium text-highlighted">Runtime theme map</p>
          <dl class="mt-4 grid gap-3 text-sm">
            <div class="flex items-center justify-between gap-3">
              <dt class="text-muted">Primary</dt>
              <dd class="font-medium text-primary">lagoon</dd>
            </div>
            <div class="flex items-center justify-between gap-3">
              <dt class="text-muted">Secondary</dt>
              <dd class="font-medium text-secondary">coral</dd>
            </div>
            <div class="flex items-center justify-between gap-3">
              <dt class="text-muted">Neutral</dt>
              <dd class="font-medium text-default">slate</dd>
            </div>
            <div class="flex items-center justify-between gap-3">
              <dt class="text-muted">Fonts</dt>
              <dd class="font-medium text-default">Public Sans / JetBrains Mono</dd>
            </div>
          </dl>
        </div>
      </div>
    </UCard>

    <div id="theme" class="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
      <UCard
        v-for="item in modules"
        :key="item.title"
        class="rounded-[calc(var(--ui-radius)*5)] border-default bg-default/90"
      >
        <div class="flex items-start gap-4">
          <div
            class="flex size-11 shrink-0 items-center justify-center rounded-2xl ring-1"
            :class="[
              item.color === 'primary' && 'bg-primary/10 text-primary ring-primary/20',
              item.color === 'secondary' && 'bg-secondary/10 text-secondary ring-secondary/20',
              item.color === 'info' && 'bg-info/10 text-info ring-info/20',
              item.color === 'warning' && 'bg-warning/10 text-warning ring-warning/20',
              item.color === 'success' && 'bg-success/10 text-success ring-success/20'
            ]"
          >
            <UIcon :name="item.icon" class="size-5" />
          </div>

          <div class="grid gap-2">
            <h2 class="text-base font-semibold text-highlighted">
              {{ item.title }}
            </h2>
            <p class="text-sm leading-6 text-toned">
              {{ item.description }}
            </p>
          </div>
        </div>
      </UCard>
    </div>

    <section id="elements" class="grid gap-4">
      <div class="flex flex-wrap items-end justify-between gap-3">
        <div class="grid gap-1">
          <p class="text-sm font-semibold uppercase tracking-[0.2em] text-muted">Elements</p>
          <h2 class="text-2xl font-semibold tracking-tight text-highlighted">
            Reusable wrappers around the Nuxt UI element primitives.
          </h2>
        </div>

        <ElementBadge color="secondary" variant="soft" icon="i-lucide-boxes">
          app/components/element/*
        </ElementBadge>
      </div>

      <div class="grid gap-4 xl:grid-cols-[minmax(0,1.2fr)_minmax(0,0.8fr)]">
        <div class="grid gap-4">
          <ElementBanner
            id="nuxt-ui-elements"
            title="Element wrappers are now available and follow Nuxt UI defaults."
            color="secondary"
            :actions="releaseBannerActions"
            :close="{ color: 'neutral', variant: 'ghost' }"
          />

          <ElementAlert
            title="System primitives are mapped into project-level components."
            description="Use Element* components in pages and feature modules to keep branding and defaults centralized."
            color="primary"
            variant="soft"
            :actions="alertActions"
          />

          <div class="grid gap-4 md:grid-cols-2">
            <ElementCard class="border-default bg-default/90">
              <template #header>
                <div class="flex items-center justify-between gap-3">
                  <div class="flex items-center gap-3">
                    <ElementAvatar
                      src="https://github.com/atinux.png"
                      alt="Nuxt maintainer"
                      :chip="{ color: 'success', inset: true }"
                    />
                    <div>
                      <p class="text-sm font-semibold text-highlighted">Avatar and Badge</p>
                      <p class="text-sm text-muted">Identity, presence and status primitives.</p>
                    </div>
                  </div>

                  <ElementBadge color="success" variant="soft" icon="i-lucide-sparkles">
                    Live
                  </ElementBadge>
                </div>
              </template>

              <div class="grid gap-5">
                <div class="flex flex-wrap items-center gap-4">
                  <ElementAvatar src="https://github.com/nuxt.png" alt="Nuxt" size="xl" />
                  <ElementAvatar alt="Vegasco UI" size="lg" />
                  <ElementAvatar text="+4" size="lg" :chip="{ color: 'warning', inset: true }" />
                  <ElementAvatarGroup size="md" :max="2">
                    <ElementAvatar
                      v-for="member in team"
                      :key="member.alt"
                      :src="member.src"
                      :alt="member.alt"
                    />
                  </ElementAvatarGroup>
                </div>

                <div class="flex flex-wrap items-center gap-3">
                  <ElementBadge color="primary" variant="solid" icon="i-lucide-rocket">
                    Shipping
                  </ElementBadge>
                  <ElementBadge color="warning" variant="outline" trailing trailing-icon="i-lucide-arrow-right">
                    Review
                  </ElementBadge>
                  <ElementBadge
                    color="neutral"
                    variant="soft"
                    :avatar="{ src: 'https://github.com/unjs.png', alt: 'UnJS' }"
                  >
                    Trusted stack
                  </ElementBadge>
                </div>

                <div class="flex flex-wrap items-center gap-3">
                  <ElementChip v-model:show="showInboxChip" text="9" color="error" size="lg">
                    <ElementButton
                      color="neutral"
                      variant="subtle"
                      icon="i-lucide-inbox"
                      aria-label="Inbox"
                    />
                  </ElementChip>

                  <ElementButton
                    color="neutral"
                    variant="ghost"
                    size="sm"
                    @click="showInboxChip = !showInboxChip"
                  >
                    Toggle chip
                  </ElementButton>
                </div>
              </div>
            </ElementCard>

            <ElementCard class="border-default bg-default/90">
              <template #header>
                <div class="flex items-center justify-between gap-3">
                  <div>
                    <p class="text-sm font-semibold text-highlighted">Buttons, Icons and Inputs</p>
                    <p class="text-sm text-muted">Action surfaces and grouped controls.</p>
                  </div>

                  <ElementIcon name="i-lucide-mouse-pointer-click" class="size-5 text-secondary" />
                </div>
              </template>

              <div class="grid gap-5">
                <div class="flex flex-wrap items-center gap-3">
                  <ElementButton icon="i-lucide-plus">
                    Primary
                  </ElementButton>
                  <ElementButton color="secondary" variant="soft" trailing trailing-icon="i-lucide-arrow-right">
                    Secondary
                  </ElementButton>
                  <ElementButton color="neutral" variant="outline" icon="i-lucide-search" square aria-label="Search" />
                </div>

                <ElementFieldGroup>
                  <ElementButton color="neutral" variant="subtle" label="Publish" />
                  <ElementButton color="neutral" variant="outline" icon="i-lucide-chevron-down" aria-label="More actions" />
                </ElementFieldGroup>

                <div class="flex flex-wrap items-center gap-3 text-sm text-toned">
                  <span>Quick search</span>
                  <ElementKbd value="meta" />
                  <ElementKbd value="k" />
                  <ElementSeparator orientation="vertical" class="h-5" decorative />
                  <ElementIcon name="i-lucide-command" class="size-4 text-primary" />
                  <span>Palette ready</span>
                </div>

                <div class="grid gap-3">
                  <div class="flex items-center justify-between gap-3 text-sm">
                    <span class="text-muted">Build completion</span>
                    <span class="font-medium text-highlighted">{{ buildProgress }}%</span>
                  </div>

                  <ElementProgress v-model="buildProgress" :max="100" color="success" status />
                </div>
              </div>
            </ElementCard>
          </div>
        </div>

        <div class="grid gap-4">
          <ElementCard class="border-default bg-default/90">
            <template #header>
              <div>
                <p class="text-sm font-semibold text-highlighted">Calendar</p>
                <p class="text-sm text-muted">Date-aware project primitives.</p>
              </div>
            </template>

            <div class="grid gap-4">
              <ElementCalendar
                :model-value="selectedCalendarValue"
                @update:model-value="updateSelectedDate"
              />

              <ElementSeparator label="Selected" icon="i-lucide-calendar-days" />

              <div class="rounded-[calc(var(--ui-radius)*2)] bg-muted px-4 py-3 text-sm text-toned">
                {{ selectedDate?.toString() }}
              </div>
            </div>
          </ElementCard>

          <ElementCollapsible
            v-model:open="isElementPanelOpen"
            class="grid gap-3 rounded-[calc(var(--ui-radius)*4)] border border-default bg-default/90 p-4"
            :unmount-on-hide="false"
          >
            <ElementButton
              color="neutral"
              variant="subtle"
              block
              :trailing-icon="isElementPanelOpen ? 'i-lucide-chevron-up' : 'i-lucide-chevron-down'"
            >
              {{ isElementPanelOpen ? 'Hide' : 'Show' }} implementation notes
            </ElementButton>

            <template #content>
              <div class="grid gap-4 pt-1">
                <p class="text-sm leading-6 text-toned">
                  Each wrapper keeps the Nuxt UI API mostly intact while setting project defaults for
                  color, variant and composition. This makes downstream pages simpler and keeps theme
                  decisions centralized.
                </p>

                <ElementSeparator />

                <div class="grid gap-3">
                  <ElementSkeleton class="h-4 w-3/4 rounded-full" />
                  <ElementSkeleton class="h-4 w-full rounded-full" />
                  <ElementSkeleton class="h-20 w-full rounded-[calc(var(--ui-radius)*2)]" />
                </div>
              </div>
            </template>
          </ElementCollapsible>
        </div>
      </div>
    </section>

    <section id="navigation" class="grid gap-4">
      <div class="flex flex-wrap items-end justify-between gap-3">
        <div class="grid gap-1">
          <p class="text-sm font-semibold uppercase tracking-[0.2em] text-muted">Navigation</p>
          <h2 class="text-2xl font-semibold tracking-tight text-highlighted">
            Project wrappers for Nuxt UI navigation primitives.
          </h2>
        </div>

        <ElementBadge color="primary" variant="soft" icon="i-lucide-navigation">
          app/components/navigation/*
        </ElementBadge>
      </div>

      <div class="grid gap-4 xl:grid-cols-[minmax(0,1.15fr)_minmax(0,0.85fr)]">
        <div class="grid gap-4">
          <UCard class="border-default bg-default/90">
            <template #header>
              <div class="flex flex-wrap items-center justify-between gap-3">
                <div class="grid gap-1">
                  <p class="text-sm font-semibold text-highlighted">Breadcrumb, Link and Pagination</p>
                  <p class="text-sm text-muted">Small navigation affordances with route-aware defaults.</p>
                </div>

                <NavigationLink
                  to="https://ui.nuxt.com/docs/components/pagination"
                  target="_blank"
                  class="inline-flex items-center gap-2 text-sm font-medium text-primary transition hover:text-primary/80"
                >
                  Open docs
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </NavigationLink>
              </div>
            </template>

            <div class="grid gap-6">
              <NavigationBreadcrumb :items="breadcrumbItems" />

              <div class="flex flex-wrap items-center gap-4">
                <NavigationLink
                  to="/#overview"
                  class="inline-flex items-center gap-2 text-sm font-medium text-highlighted transition hover:text-primary"
                >
                  <UIcon name="i-lucide-arrow-up-right" class="size-4" />
                  Back to overview
                </NavigationLink>

                <NavigationLink
                  to="https://ui.nuxt.com/docs/components/link"
                  target="_blank"
                  class="inline-flex items-center gap-2 text-sm text-muted transition hover:text-highlighted"
                >
                  External resource
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </NavigationLink>
              </div>

              <NavigationPagination
                v-model:page="navigationPage"
                :total="96"
                :items-per-page="8"
                show-edges
              />
            </div>
          </UCard>

          <UCard class="border-default bg-default/90">
            <template #header>
              <div>
                <p class="text-sm font-semibold text-highlighted">Navigation menu and tabs</p>
                <p class="text-sm text-muted">Higher-order wayfinding with nested content and stateful panels.</p>
              </div>
            </template>

            <div class="grid gap-6">
              <NavigationMenu
                :items="navigationMenuItems"
                content-orientation="vertical"
                class="rounded-[calc(var(--ui-radius)*3)] border border-default bg-muted/40 px-2 py-2"
              />

              <NavigationTabs
                v-model="activeTab"
                :items="tabItems"
              />
            </div>
          </UCard>
        </div>

        <div class="grid gap-4">
          <UCard class="border-default bg-default/90">
            <template #header>
              <div>
                <p class="text-sm font-semibold text-highlighted">Stepper</p>
                <p class="text-sm text-muted">A compact progression model for multi-stage flows.</p>
              </div>
            </template>

            <NavigationStepper
              v-model="activeStep"
              orientation="vertical"
              :items="stepperItems"
              class="rounded-[calc(var(--ui-radius)*3)] bg-muted/40 p-3"
            />
          </UCard>

          <UCard class="border-default bg-default/90">
            <template #header>
              <div>
                <p class="text-sm font-semibold text-highlighted">Command palette</p>
                <p class="text-sm text-muted">Fuzzy search for routes and lightweight actions.</p>
              </div>
            </template>

            <div class="grid gap-4">
              <NavigationCommandPalette
                v-model:search-term="commandSearchTerm"
                placeholder="Search routes or actions..."
                :groups="commandGroups"
              />

              <p class="text-sm text-muted">
                Search term:
                <span class="font-medium text-highlighted">{{ commandSearchTerm || 'empty' }}</span>
              </p>
            </div>
          </UCard>

          <UCard class="border-default bg-default/90">
            <template #header>
              <div>
                <p class="text-sm font-semibold text-highlighted">Footer columns</p>
                <p class="text-sm text-muted">Structured footer navigation for grouped destinations.</p>
              </div>
            </template>

            <NavigationFooterColumns
              :columns="footerColumns"
              class="rounded-[calc(var(--ui-radius)*3)] bg-muted/30 px-4 py-5"
            />
          </UCard>
        </div>
      </div>
    </section>

    <UCard id="content" class="border-default bg-elevated/40">
      <template #header>
        <div class="flex items-center gap-3">
          <div class="flex size-10 items-center justify-center rounded-[calc(var(--ui-radius)*1.5)] bg-secondary/10 text-secondary ring-1 ring-secondary/20">
            <UIcon name="i-lucide-component" class="size-5" />
          </div>

          <div>
            <p class="text-sm font-semibold text-highlighted">Layout component map</p>
            <p class="text-sm text-muted">App, Container, Error, Footer, Header, Main and Theme are now wrapped as reusable components.</p>
          </div>
        </div>
      </template>

      <div class="grid gap-3 sm:grid-cols-2 xl:grid-cols-4">
        <UBadge color="primary" variant="soft">LayoutApp</UBadge>
        <UBadge color="secondary" variant="soft">LayoutContainer</UBadge>
        <UBadge color="info" variant="soft">LayoutHeader</UBadge>
        <UBadge color="warning" variant="soft">LayoutMain</UBadge>
        <UBadge color="success" variant="soft">LayoutFooter</UBadge>
        <UBadge color="error" variant="soft">LayoutError</UBadge>
        <UBadge color="neutral" variant="soft">LayoutTheme</UBadge>
        <UBadge color="primary" variant="soft">Element*</UBadge>
        <UBadge color="secondary" variant="soft">Navigation*</UBadge>
      </div>
    </UCard>

    <section id="forms" class="grid gap-4">
      <div class="flex flex-wrap items-end justify-between gap-3">
        <div class="grid gap-1">
          <p class="text-sm font-semibold uppercase tracking-[0.2em] text-muted">Forms</p>
          <h2 class="text-2xl font-semibold tracking-tight text-highlighted">
            Project-level wrappers for the full Nuxt UI form surface.
          </h2>
        </div>

        <div class="flex flex-wrap gap-2">
          <UBadge
            v-for="component in formComponents"
            :key="component"
            color="secondary"
            variant="soft"
          >
            {{ component }}
          </UBadge>
        </div>
      </div>

      <FormShowcase />
    </section>
  </section>
</template>
