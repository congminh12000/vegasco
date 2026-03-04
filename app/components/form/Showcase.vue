<script setup lang="ts">
const toast = useToast()

const statusOptions = [
  { label: 'Draft', value: 'draft' },
  { label: 'Review', value: 'review' },
  { label: 'Published', value: 'published' }
]

const accessOptions = [
  {
    label: 'Open workspace',
    description: 'Allow stakeholders to review the form preview link.',
    value: 'open'
  },
  {
    label: 'Private handoff',
    description: 'Restrict access to the design and engineering owners.',
    value: 'private'
  },
  {
    label: 'Launch mode',
    description: 'Expose the release candidate to the full internal team.',
    value: 'launch'
  }
]

const stackOptions = [
  {
    label: 'Nuxt UI',
    description: 'Design system primitives and accessible interactions.',
    value: 'nuxt-ui'
  },
  {
    label: 'Nuxt Content',
    description: 'Content-driven pages and docs blocks.',
    value: 'content'
  },
  {
    label: 'Nitro API',
    description: 'Backend endpoints for uploads and preview data.',
    value: 'nitro'
  }
]

const teammateOptions = [
  { label: 'Minh Phan', id: 'minh', description: 'Frontend lead' },
  { label: 'Alex Tran', id: 'alex', description: 'Product designer' },
  { label: 'Nina Le', id: 'nina', description: 'QA reviewer' }
]

const channelOptions = [
  { label: 'Email', value: 'email' },
  { label: 'Slack', value: 'slack' },
  { label: 'Discord', value: 'discord' },
  { label: 'Linear', value: 'linear' }
]

const technologyOptions = [
  'Nuxt 4',
  'Vue 3.5',
  'Nuxt UI',
  'Tailwind CSS',
  'Nitro',
  'TypeScript'
]

const formState = reactive<Record<string, any>>({
  projectName: 'Vegasco Form Suite',
  status: 'review',
  assignee: 'alex',
  technologies: ['Nuxt UI', 'TypeScript'],
  budget: 12,
  audienceTags: ['B2B', 'Internal'],
  access: 'private',
  modules: ['nuxt-ui', 'content'],
  accentColor: '#0F9A8D',
  launchDate: undefined,
  publishTime: undefined,
  launchWindow: 45,
  notifications: true,
  acceptedTerms: false,
  notes: 'Build a reusable internal form kit with parity to the current design system.',
  attachments: null,
  otp: [],
  channels: ['email', 'slack']
})

const previewState = computed(() => JSON.stringify({
  ...formState,
  attachments: Array.isArray(formState.attachments)
    ? formState.attachments.map((file: File) => file.name)
    : formState.attachments?.name ?? null,
  launchDate: formState.launchDate ? String(formState.launchDate) : null,
  publishTime: formState.publishTime ? String(formState.publishTime) : null
}, null, 2))

function validate(state: Record<string, any>) {
  const errors: Array<{ name: string, message: string }> = []

  if (!state.projectName || state.projectName.trim().length < 4) {
    errors.push({ name: 'projectName', message: 'Project name must be at least 4 characters.' })
  }

  if (!state.status) {
    errors.push({ name: 'status', message: 'Choose a status before submitting.' })
  }

  if (!state.assignee) {
    errors.push({ name: 'assignee', message: 'Pick a teammate from the searchable menu.' })
  }

  if (!state.technologies?.length) {
    errors.push({ name: 'technologies', message: 'Add at least one stack item.' })
  }

  if (!state.acceptedTerms) {
    errors.push({ name: 'acceptedTerms', message: 'You need to confirm the rollout checklist.' })
  }

  return errors
}

function handleSubmit() {
  toast.add({
    title: 'Form kit preview submitted',
    description: `Payload ready for ${formState.assignee || 'unassigned'} reviewer.`,
    color: 'success',
    icon: 'i-lucide-check-circle-2'
  })
}

function handleError() {
  toast.add({
    title: 'Validation incomplete',
    description: 'Review the highlighted fields before submitting the demo payload.',
    color: 'error',
    icon: 'i-lucide-circle-alert'
  })
}
</script>

<template>
  <div class="grid gap-6 xl:grid-cols-[minmax(0,1.5fr)_minmax(320px,0.9fr)]">
    <Form
      :state="formState"
      :validate="validate"
      class="grid gap-6"
      @submit="handleSubmit"
      @error="handleError"
    >
      <UCard class="rounded-[calc(var(--ui-radius)*5)] border-default bg-default/90">
        <template #header>
          <div class="flex items-start justify-between gap-4">
            <div class="grid gap-1">
              <p class="text-sm font-semibold text-highlighted">Form primitives</p>
              <p class="text-sm text-toned">
                Every field below is rendered through the new `Form*` wrapper components backed by Nuxt UI.
              </p>
            </div>

            <UBadge color="primary" variant="soft">19 components</UBadge>
          </div>
        </template>

        <div class="grid gap-6 md:grid-cols-2">
          <FormField
            name="projectName"
            label="Project name"
            description="Basic text input with icon, validation and semantic theme tokens."
            required
          >
            <FormInput
              v-model="formState.projectName"
              placeholder="Enter the kit name"
              icon="i-lucide-folder-pen"
            />
          </FormField>

          <FormField
            name="budget"
            label="Estimated sprint"
            description="Number field with built-in increment and decrement controls."
          >
            <FormInputNumber
              v-model="formState.budget"
              :min="1"
              :max="24"
              placeholder="Weeks"
            />
          </FormField>

          <FormField
            name="status"
            label="Release status"
            description="Native style select for fixed workflow states."
            required
          >
            <FormSelect
              v-model="formState.status"
              :items="statusOptions"
              placeholder="Select a status"
              value-key="value"
            />
          </FormField>

          <FormField
            name="assignee"
            label="Assignee"
            description="Searchable select menu using object items."
            required
          >
            <FormSelectMenu
              v-model="formState.assignee"
              :items="teammateOptions"
              placeholder="Choose a reviewer"
              value-key="id"
              clear
            />
          </FormField>

          <FormField
            name="technologies"
            label="Tech stack"
            description="Autocomplete input menu with tag-style multiple selection."
            required
          >
            <FormInputMenu
              v-model="formState.technologies"
              :items="technologyOptions"
              placeholder="Add technologies"
              multiple
              create-item
            />
          </FormField>

          <FormField
            name="audienceTags"
            label="Audience tags"
            description="Freeform tags input with duplicate prevention."
          >
            <FormInputTags
              v-model="formState.audienceTags"
              placeholder="Type a tag and press enter"
              :max="6"
            />
          </FormField>

          <FormField
            name="launchDate"
            label="Launch date"
            description="Locale-aware date field from Nuxt UI."
          >
            <FormInputDate v-model="formState.launchDate" />
          </FormField>

          <FormField
            name="publishTime"
            label="Publish time"
            description="Segmented time field with 24-hour cycle."
          >
            <FormInputTime
              v-model="formState.publishTime"
              :hour-cycle="24"
              icon="i-lucide-clock-3"
            />
          </FormField>

          <FormField
            name="notes"
            label="Implementation notes"
            description="Textarea for handoff details."
            class="md:col-span-2"
          >
            <FormTextarea
              v-model="formState.notes"
              :rows="4"
              autoresize
              placeholder="Describe the expected implementation details"
            />
          </FormField>
        </div>
      </UCard>

      <UCard class="rounded-[calc(var(--ui-radius)*5)] border-default bg-default/90">
        <template #header>
          <div class="grid gap-1">
            <p class="text-sm font-semibold text-highlighted">Selection and state controls</p>
            <p class="text-sm text-toned">
              Grouped options, switches, slider controls and file handling are part of the same wrapper set.
            </p>
          </div>
        </template>

        <div class="grid gap-6 md:grid-cols-2">
          <FormField
            name="access"
            label="Workspace access"
            description="Radio group for a single decision."
          >
            <FormRadioGroup
              v-model="formState.access"
              :items="accessOptions"
              variant="card"
              value-key="value"
            />
          </FormField>

          <FormField
            name="modules"
            label="Enabled modules"
            description="Checkbox group for multi-selection."
          >
            <FormCheckboxGroup
              v-model="formState.modules"
              :items="stackOptions"
              variant="list"
              value-key="value"
            />
          </FormField>

          <FormField
            name="channels"
            label="Notification channels"
            description="Single checkbox plus a checkbox group can coexist in the same form."
          >
            <div class="grid gap-4">
              <FormCheckbox
                v-model="formState.acceptedTerms"
                label="Approve rollout checklist"
                description="Required before publishing the demo payload."
              />

              <FormCheckboxGroup
                v-model="formState.channels"
                :items="channelOptions"
                orientation="horizontal"
                variant="card"
              />
            </div>
          </FormField>

          <FormField
            name="notifications"
            label="Automated alerts"
            description="Switch for binary state with label and helper copy."
          >
            <FormSwitch
              v-model="formState.notifications"
              label="Enable release alerts"
              description="Send status updates to the selected channels."
            />
          </FormField>

          <FormField
            name="launchWindow"
            label="Launch confidence"
            description="Slider control for quick numeric input."
          >
            <FormSlider
              v-model="formState.launchWindow"
              :min="0"
              :max="100"
              :step="5"
              tooltip
            />
          </FormField>

          <FormField
            name="accentColor"
            label="Accent color"
            description="Visual color selection for theming tokens."
          >
            <FormColorPicker v-model="formState.accentColor" />
          </FormField>

          <FormField
            name="otp"
            label="Preview OTP"
            description="PIN input for confirmation flows."
          >
            <FormPinInput
              v-model="formState.otp"
              :length="6"
              placeholder="○"
              otp
            />
          </FormField>

          <FormField
            name="attachments"
            label="Attachments"
            description="File upload with drag and drop support."
            class="md:col-span-2"
          >
            <FormFileUpload
              v-model="formState.attachments"
              class="min-h-44 w-full"
              label="Drop design specs here"
              description="PDF, PNG or JPG up to your local browser limit."
              accept=".pdf,image/*"
              layout="list"
              multiple
            />
          </FormField>
        </div>

        <template #footer>
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="flex flex-wrap gap-2">
              <UBadge color="neutral" variant="soft">`FormInput`</UBadge>
              <UBadge color="neutral" variant="soft">`FormSelectMenu`</UBadge>
              <UBadge color="neutral" variant="soft">`FormFileUpload`</UBadge>
            </div>

            <UButton type="submit" icon="i-lucide-send">
              Submit demo
            </UButton>
          </div>
        </template>
      </UCard>
    </Form>

    <UCard class="rounded-[calc(var(--ui-radius)*5)] border-default bg-elevated/40">
      <template #header>
        <div class="grid gap-1">
          <p class="text-sm font-semibold text-highlighted">Live payload preview</p>
          <p class="text-sm text-toned">
            Quick readout to confirm the wrappers propagate `v-model` and native form state correctly.
          </p>
        </div>
      </template>

      <pre class="overflow-auto rounded-[calc(var(--ui-radius)*3)] bg-muted px-4 py-3 text-xs leading-6 text-toned">{{ previewState }}</pre>
    </UCard>
  </div>
</template>
