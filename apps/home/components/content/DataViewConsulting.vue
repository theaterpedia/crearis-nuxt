<template>
  <div>
    <SectionContainer background="accent">
      <Heading
        :content="pageTitle"
        is="h3"
      />
      <p class="text-neutral-600 mt-2">Fragen und Antworten</p>
    </SectionContainer>

    <!-- Stepper Navigation -->
    <StepperRoot v-model="consulting.state.step" class="flex gap-2 w-full pt-2 pb-14 bg-accent">
      <StepperItem
        v-for="(step, index) in steps"
        :key="index"
        :step="index + 1"
        :completed="index + 1 < consulting.state.step"
        :disabled="index === steps.length - 1"
        class="w-full flex justify-center gap-2 cursor-pointer group data-[disabled]:pointer-events-none relative px-4"
        :title="step.title"
      >
        <StepperTrigger 
          aria-describedby="undefined" 
          class="inline-flex items-center fill-neutral-400 group-data-[disabled]:fill-neutral-600 group-data-[state=completed]:fill-primary group-data-[state=active]:fill-primary-contrast justify-center rounded-full w-10 h-10 shrink-0 focus:shadow-[0_0_0_2px] focus:shadow-black focus:outline-none"
        >
          <StepperIndicator 
            :step="index" 
            class="bg-neutral-200 group-data-[disabled]:bg-accent group-data-[state=completed]:bg-neutral-50 group-data-[state=active]:bg-primary"
          >
            <SfIconCalendar v-if="index === 0" size="lg" />
            <SfIconTune v-else-if="index === 1" size="lg" />
            <SfIconPerson v-else-if="index === 2" size="lg" />
            <SfIconCheck v-else size="lg" />
          </StepperIndicator>
          <div class="absolute text-center top-full left-0 w-full mt-2">
            <StepperTitle 
              :class="index + 1 === consulting.state.step ? 'text-primary' : 'text-neutral-300'" 
              class="font-medium text-neutral-400 group-data-[disabled]:text-neutral-600"
            >
              {{ step.title }}
            </StepperTitle>
          </div>
        </StepperTrigger>
        <StepperSeparator 
          v-if="index < steps.length - 1"
          class="absolute block top-4 left-[calc(50%+30px)] right-[calc(-50%+20px)] h-0.5 rounded-full group-data-[disabled]:bg-neutral-700 bg-neutral-500 group-data-[state=completed]:bg-primary shrink-0"
        />
      </StepperItem>
    </StepperRoot>

    <SectionContainer>
      <Columns gap="medium">
        <!-- Left: Info/Context (changes per step) -->
        <Column>
          <div class="bg-neutral-50 p-6 rounded-lg">
            <!-- Step 1: Categories summary -->
            <template v-if="consulting.state.step === 1">
              <Prose>
                <template v-if="selections.length > 0">
                  <h3>Deine Themen</h3>
                  <ul>
                    <li v-for="sel in selections" :key="sel.category">
                      <strong>{{ getCategoryLabel(sel) }}</strong>
                      <span v-if="sel.options?.length" class="block text-sm text-neutral-500">
                        {{ sel.options.join(', ') }}
                      </span>
                      <span v-if="sel.text" class="block text-sm text-neutral-600 mt-1">
                        „{{ sel.text }}"
                      </span>
                    </li>
                  </ul>
                </template>
                <template v-else>
                  <p class="text-neutral-500">
                    Wähle einen freien Termin für ein 15-minütiges Beratungsgespräch.
                  </p>
                </template>
              </Prose>
            </template>

            <!-- Step 2: Consultant info -->
            <template v-else-if="consulting.state.step === 2">
              <div class="flex items-start gap-4">
                <div class="w-32 h-32 rounded-full flex-shrink-0 overflow-hidden bg-primary-100 flex items-center justify-center">
                  <img 
                    v-if="consulting.selectedSlot.value?.photoUrl" 
                    :src="consulting.selectedSlot.value.photoUrl" 
                    :alt="consulting.selectedSlot.value?.hostName"
                    class="w-full h-full object-cover"
                  />
                  <SfIconPerson v-else class="w-16 h-16 text-primary" />
                </div>
                <div>
                  <p class="text-sm text-neutral-500 uppercase tracking-wide">Fragen & Antworten mit</p>
                  <h3 class="text-xl font-bold">{{ consulting.selectedSlot.value?.hostName }}</h3>
                  <p class="text-sm text-neutral-600 mt-2">
                    {{ consulting.formatDate(consulting.selectedSlot.value?.start || '') }}<br>
                    {{ consulting.formatTime(consulting.selectedSlot.value?.start || '') }} Uhr
                  </p>
                </div>
              </div>
              <Prose class="mt-4">
                <p class="text-sm text-neutral-600">
                  Wie wollen wir reden?<br>
                  - per Video-Call (empfohlen)<br>
                  - oder am Telefon
                </p>
              </Prose>
            </template>

            <!-- Step 3: Full summary before checkout -->
            <template v-else-if="consulting.state.step === 3">
              <Prose>
                <h2>Zusammenfassung</h2>
                <p v-if="productRef">
                  <span class="text-sm text-neutral-500">Kurs:</span><br>
                  <strong>{{ productRef }}</strong>
                </p>
                <p>
                  <span class="text-sm text-neutral-500">Termin:</span><br>
                  <strong>{{ consulting.formatDate(consulting.selectedSlot.value?.start || '') }}</strong>,
                  {{ consulting.formatTime(consulting.selectedSlot.value?.start || '') }} Uhr
                </p>
                <p>
                  <span class="text-sm text-neutral-500">Berater:</span><br>
                  <strong>{{ consulting.selectedSlot.value?.hostName }}</strong>
                </p>
                <p>
                  <span class="text-sm text-neutral-500">Modus:</span><br>
                  <strong>{{ consulting.state.callType === 'video' ? 'Video-Call (MS Teams)' : 'Telefon' }}</strong>
                </p>
                <template v-if="selections.length > 0">
                  <p class="text-sm text-neutral-500 mb-1">Themen:</p>
                  <ul class="text-sm">
                    <li v-for="sel in selections" :key="sel.category">
                      {{ getCategoryLabel(sel) }}
                      <span v-if="sel.options?.length" class="text-neutral-500">
                        ({{ sel.options.join(', ') }})
                      </span>
                    </li>
                  </ul>
                </template>
              </Prose>
            </template>

            <!-- Step 4: Confirmation (minimal left panel) -->
            <template v-else>
              <Prose>
                <h2>Vielen Dank!</h2>
                <p>Deine Beratung wurde gebucht.</p>
              </Prose>
            </template>
          </div>
        </Column>

        <!-- Right: Stepper Content -->
        <Column class="checkout-card bg-neutral-50">
          
          <!-- Step 1: Select Slot -->
          <div v-if="consulting.state.step === 1">
            <h3 class="text-lg font-bold mb-4">Termin auswählen</h3>
            
            <!-- Turn of the year 2026/27 (HP 2026-12-23): plain text, above the slots and the empty
                 state alike (outside the v-if chain); hides itself from FRI 8.1. -->
            <div v-if="showYearEndNote" class="mb-6 text-center text-neutral-700 space-y-1">
              <p>Telefonische Beratung zwischen den Jahren, auf Anfrage per E-Mail:</p>
              <p>Mi 30.12., 18–20 Uhr (Anfrage bis Mo 28.12.)</p>
              <p>Di 5.1., 17–19 Uhr (Anfrage bis So 3.1.)</p>
              <p>Online-Teaser: Do 7.1. abends · ab Mo 11.1. wieder reguläre Beratung</p>
            </div>
            
            <!-- Loading State -->
            <div v-if="consulting.isLoading.value" class="text-center py-8">
              <SfLoaderCircular size="lg" />
              <p class="mt-4 text-neutral-500">Termine werden geladen...</p>
            </div>
            
            <!-- Error State -->
            <div v-else-if="consulting.error.value" class="bg-red-50 p-4 rounded-lg">
              <p class="text-red-700">{{ consulting.error.value }}</p>
              <SfButton @click="consulting.fetchSlots()" variant="secondary" class="mt-4">
                Erneut versuchen
              </SfButton>
            </div>
            
            <!-- No Slots -->
            <div v-else-if="Object.keys(consulting.slotsByDate.value).length === 0" class="py-8">
              <div class="text-center">
                <p class="text-neutral-500">Keine freien Termine im gewählten Zeitraum.</p>
                <p class="text-sm text-neutral-400 mt-2">
                  Zeitraum: {{ formatDateRange(consulting.startDate, consulting.endDate) }}
                </p>
              </div>
              <!-- A way forward when no slot is free: the phone, and the email inquiry (lands in Odoo).
                   email-only: the dialog's video-call button would navigate back to /beratung (a loop). -->
              <p class="mt-6 text-center text-neutral-700">
                Telefon: <a href="tel:+499117808476" class="underline">+49 911 7808476</a>
              </p>
              <div class="mt-6">
                <ConsultingDialog
                  variant="email-only"
                  :productRef="productRef"
                  :domainCode="domainCode || 'dasei'"
                  callPhone="+49 911 7808476"
                  email="service@dasei.eu"
                />
              </div>
            </div>
            
            <!-- Slots by Date -->
            <div v-else class="space-y-6">
              <div 
                v-for="(slots, dateKey) in consulting.slotsByDate.value" 
                :key="dateKey"
                class="border-b border-neutral-200 pb-4 last:border-b-0"
              >
                <h4 class="font-semibold text-neutral-700 mb-3">
                  {{ consulting.formatDate(dateKey + 'T00:00:00') }}
                </h4>
                <div class="flex flex-wrap gap-2">
                  <button
                    v-for="slot in slots"
                    :key="slot.slotKey"
                    @click="selectSlotAndAdvance(slot)"
                    :class="[
                      'px-4 py-2 rounded-lg border-2 transition-all',
                      consulting.selectedSlot.value?.slotKey === slot.slotKey
                        ? 'border-primary bg-primary text-primary-contrast font-semibold'
                        : 'border-neutral-200 bg-white hover:border-primary hover:bg-primary-50'
                    ]"
                  >
                    {{ consulting.formatTime(slot.start) }}
                  </button>
                </div>
              </div>
            </div>
            
            <!-- Selected Slot Summary -->
            <div v-if="consulting.selectedSlot.value" class="mt-6 p-4 bg-primary-50 rounded-lg border border-primary">
              <p class="font-semibold">Ausgewählter Termin:</p>
              <p class="text-lg">
                {{ consulting.formatDate(consulting.selectedSlot.value.start) }}, 
                {{ consulting.formatTime(consulting.selectedSlot.value.start) }} Uhr
              </p>
              <p class="text-sm text-neutral-600">
                mit {{ consulting.selectedSlot.value.hostName }}
              </p>
            </div>
            
            <!-- Navigation -->
            <div class="flex justify-end mt-6">
              <SfButton 
                @click="consulting.nextStep()"
                :disabled="!consulting.canProceedToContact.value"
                style="background-color: var(--color-primary-bg); color: var(--color-primary-contrast)"
              >
                Weiter
              </SfButton>
            </div>
          </div>
          
          <!-- Step 2: Call Options -->
          <div v-else-if="consulting.state.step === 2">
            <h3 class="text-lg font-bold mb-4">Gesprächsoptionen</h3>
            
            <div class="space-y-4">
              <!-- Video Call Option -->
              <label 
                :class="[
                  'flex items-start gap-4 p-4 rounded-lg border-2 cursor-pointer transition-all',
                  consulting.state.callType === 'video' 
                    ? 'border-primary bg-primary-50' 
                    : 'border-neutral-200 bg-white hover:border-neutral-300'
                ]"
              >
                <input 
                  type="radio" 
                  name="callType" 
                  value="video" 
                  v-model="consulting.state.callType"
                  class="mt-1"
                >
                <div>
                  <span class="font-semibold block">Video-Call</span>
                  <span class="text-sm text-neutral-600">
                    Du erhältst einen Microsoft Teams Link per E-Mail. 
                    Bildschirmfreigabe für Dokumente möglich.
                  </span>
                </div>
              </label>
              
              <!-- Phone Call Option -->
              <label 
                :class="[
                  'flex items-start gap-4 p-4 rounded-lg border-2 cursor-pointer transition-all',
                  consulting.state.callType === 'phone' 
                    ? 'border-primary bg-primary-50' 
                    : 'border-neutral-200 bg-white hover:border-neutral-300'
                ]"
              >
                <input 
                  type="radio" 
                  name="callType" 
                  value="phone" 
                  v-model="consulting.state.callType"
                  class="mt-1"
                >
                <div>
                  <span class="font-semibold block">Telefon</span>
                  <span class="text-sm text-neutral-600">
                    Ich rufe dich zur vereinbarten Zeit an.
                  </span>
                </div>
              </label>
              
              <!-- Cancellation Option (only for slots > 3.5 days ahead) -->
              <div v-if="canShowCancellationOption" class="mt-4 p-4 bg-neutral-100 rounded-lg">
                <label class="flex items-start gap-3 cursor-pointer">
                  <input 
                    type="checkbox" 
                    v-model="consulting.state.allowCancellation"
                    class="mt-1 rounded"
                  >
                  <span class="text-sm text-neutral-700">
                    Ich möchte den Termin ggf. selbst absagen können
                    <span class="block text-xs text-neutral-500 mt-1">
                      (Bei kurzfristigen Absagen &lt; 6h bitte direkt kontaktieren)
                    </span>
                  </span>
                </label>
              </div>
            </div>
            
            <!-- Navigation -->
            <div class="flex justify-between mt-6">
              <SfButton @click="consulting.prevStep()" type="button" variant="secondary">
                <SfIconArrowBack size="sm" class="mr-1" />
                Zurück
              </SfButton>
              <SfButton 
                @click="consulting.nextStep()"
                style="background-color: var(--color-primary-bg); color: var(--color-primary-contrast)"
              >
                Weiter
              </SfButton>
            </div>
          </div>
          
          <!-- Step 3: Contact Information -->
          <div v-else-if="consulting.state.step === 3">
            <h3 class="text-lg font-bold mb-4">Kontaktdaten</h3>
            
            <form @submit.prevent="handleContactSubmit" class="space-y-4 flex flex-col h-full">
              <div class="flex gap-4">
                <label class="flex-1">
                  <UiFormLabel>Vorname *</UiFormLabel>
                  <SfInput 
                    v-model="consulting.state.contact.vorname" 
                    name="vorname" 
                    required 
                    type="text" 
                  />
                </label>
                <label class="flex-1">
                  <UiFormLabel>Nachname *</UiFormLabel>
                  <SfInput 
                    v-model="consulting.state.contact.nachname" 
                    name="nachname" 
                    required 
                    type="text" 
                  />
                </label>
              </div>
              
              <label class="block">
                <UiFormLabel>E-Mail *</UiFormLabel>
                <SfInput 
                  v-model="consulting.state.contact.email" 
                  name="email" 
                  required 
                  type="email" 
                />
              </label>
              
              <label class="block">
                <UiFormLabel>Telefon *</UiFormLabel>
                <SfInput 
                  v-model="consulting.state.contact.mobil" 
                  name="mobil" 
                  type="tel"
                  required
                />
              </label>
              
              <label class="flex-1 flex flex-col">
                <UiFormLabel>Anmerkungen (optional)</UiFormLabel>
                <SfTextarea 
                  v-model="consulting.state.notes" 
                  name="notes"
                  placeholder="z.B. konkrete Fragen oder Themen für das Gespräch"
                  class="flex-1 min-h-[80px]"
                />
              </label>
              
              <!-- Navigation -->
              <div class="flex justify-between mt-6">
                <SfButton @click="consulting.prevStep()" type="button" variant="secondary">
                  <SfIconArrowBack size="sm" class="mr-1" />
                  Zurück
                </SfButton>
                <SfButton 
                  type="button"
                  @click="handleContactSubmit"
                  :disabled="!consulting.isContactValid.value || consulting.isSubmitting.value"
                  style="background-color: var(--color-primary-bg); color: var(--color-primary-contrast)"
                >
                  <SfLoaderCircular v-if="consulting.isSubmitting.value" size="sm" class="mr-2" />
                  Termin buchen
                </SfButton>
              </div>
            </form>
          </div>
          
          <!-- Step 4: Confirmation -->
          <div v-else-if="consulting.state.step === 4 || consulting.state.step === 5">
            <!-- Success -->
            <div v-if="consulting.result.value?.success" class="text-center py-8">
              <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-4">
                <SfIconCheck class="w-8 h-8 text-green-600" />
              </div>
              <h3 class="text-xl font-bold text-green-700 mb-2">Termin gebucht!</h3>
              <p class="text-neutral-600 mb-4">
                Du erhältst in Kürze eine Bestätigung per E-Mail an<br>
                <strong>{{ consulting.state.contact.email }}</strong>
              </p>
              <div class="p-4 bg-neutral-100 rounded-lg inline-block">
                <p class="text-sm text-neutral-600">Dein Termin:</p>
                <p class="font-semibold text-lg">
                  {{ consulting.result.value.start ? consulting.formatDate(consulting.result.value.start) : '' }}, 
                  {{ consulting.result.value.start ? consulting.formatTime(consulting.result.value.start) : '' }} Uhr
                </p>
                <p class="text-neutral-600">mit {{ consulting.result.value.hostName }}</p>
              </div>
              <!-- User's message fragment -->
              <div v-if="consulting.state.notes" class="mt-4 p-4 bg-primary-50 border border-primary-200 rounded-lg text-left max-w-md mx-auto">
                <p class="text-sm text-neutral-600 mb-1">Deine Nachricht:</p>
                <p class="text-neutral-800 whitespace-pre-wrap">{{ consulting.state.notes }}</p>
              </div>
              <div class="mt-8">
                <SfButton as="a" href="/" variant="secondary">
                  Zur Startseite
                </SfButton>
              </div>
            </div>
            
            <!-- Error -->
            <div v-else-if="consulting.result.value?.error" class="text-center py-8">
              <div class="w-16 h-16 bg-red-100 rounded-full flex items-center justify-center mx-auto mb-4">
                <SfIconClose class="w-8 h-8 text-red-600" />
              </div>
              <h3 class="text-xl font-bold text-red-700 mb-2">Buchung fehlgeschlagen</h3>
              <p class="text-neutral-600 mb-4">{{ consulting.result.value.error }}</p>
              <SfButton @click="consulting.prevStep()" variant="secondary">
                Zurück
              </SfButton>
            </div>
          </div>
          
        </Column>
      </Columns>
    </SectionContainer>
  </div>
</template>

<script lang="ts" setup>
import { computed, onMounted } from 'vue'
import { StepperRoot, StepperItem, StepperTrigger, StepperIndicator, StepperTitle, StepperSeparator } from 'radix-vue'
import { 
  SfButton, 
  SfInput, 
  SfTextarea,
  SfLoaderCircular, 
  SfIconArrowBack,
  SfIconCalendarToday,
  SfIconPerson,
  SfIconCheck,
  SfIconClose,
  SfIconTune,
  Prose,
} from '#components'
import { useConsultingSlots, type ConsultingPreset } from '~/composables/useConsultingSlots'

// Alias for template
const SfIconCalendar = SfIconCalendarToday

const props = defineProps({
  preset: {
    type: String as PropType<ConsultingPreset>,
    default: 'default',
  },
  startDate: {
    type: Date,
    default: undefined,
  },
  endDate: {
    type: Date,
    default: undefined,
  },
  /**
   * Pre-selected consultation selections from URL.
   * Example: [{ category: 'schedules', label: 'Verläufe', options: ['blockverlauf'], text: 'My question' }]
   */
  selections: {
    type: Array as PropType<Array<{ category: string; label?: string; overline?: string; options?: string[]; text?: string }>>,
    default: () => [],
  },
  /**
   * Product shortcode/reference from URL.
   * Example: 'm18w'
   */
  productRef: {
    type: String,
    default: undefined,
  },
  /**
   * Domain code override for GraphQL.
   * Example: 'dasei1'
   */
  domainCode: {
    type: String,
    default: undefined,
  },
  /**
   * Title override for the page heading.
   * Example: 'Vertiefung' → displays as 'Beratung: Vertiefung'
   */
  title: {
    type: String,
    default: undefined,
  },
  /**
   * Ticket ID for consulting booking (from URL param)
   */
  ticketId: {
    type: String,
    default: undefined,
  },
})

// Computed page title (override or from preset)
const pageTitle = computed(() => {
  if (props.title) {
    return `Beratung: ${props.title}`
  }
  return consulting.presetConfig.title
})

// Initialize consulting composable
const consulting = useConsultingSlots({
  preset: props.preset,
  startDate: props.startDate,
  endDate: props.endDate,
  selections: props.selections,
  productRef: props.productRef,
  domainCode: props.domainCode,
  ticketId: props.ticketId,
})

// Stepper configuration
const steps = [
  { title: 'Termin', name: 'slot' },
  { title: 'Optionen', name: 'options' },
  { title: 'Kontakt', name: 'contact' },
  { title: 'Bestätigung', name: 'confirm' },
]

// Fallback category labels (used when label not passed in selection)
const fallbackCategoryLabels: Record<string, string> = {
  prerequisites: 'Voraussetzungen',
  terms_and_options: 'Zahlungsbedingungen',
  topics: 'Profile',
  schedules: 'Verläufe',
  custom: 'Individuell',
}

// Get label for a selection (prefer passed label, fallback to hardcoded)
const getCategoryLabel = (sel: { category: string; label?: string }) => {
  return sel.label || fallbackCategoryLabels[sel.category] || sel.category
}

// Computed: selections for template access
const selections = computed(() => consulting.state.consultation.selections)

// Computed: check if selected slot is more than 3.5 days (84 hours) from now
const canShowCancellationOption = computed(() => {
  const slot = consulting.selectedSlot.value
  if (!slot) return false
  const slotTime = new Date(slot.start).getTime()
  const now = Date.now()
  const hoursUntilSlot = (slotTime - now) / (1000 * 60 * 60)
  return hoursUntilSlot > 84 // 3.5 days = 84 hours
})

// Format date range for display
const formatDateRange = (start: Date, end: Date): string => {
  const opts: Intl.DateTimeFormatOptions = { day: 'numeric', month: 'long' }
  return `${start.toLocaleDateString('de-DE', opts)} – ${end.toLocaleDateString('de-DE', opts)}`
}

// Select slot and auto-advance to step 2
const selectSlotAndAdvance = (slot: any) => {
  consulting.selectSlot(slot)
  consulting.nextStep()
}

// Handle contact form submission
const handleContactSubmit = async () => {
  await consulting.submit()
}

// Fetch slots on mount
// The year-end note in the empty state (HP 2026-12-23) stops showing on FRI 2027-01-08,
// when regular consulting windows are back.
const showYearEndNote = computed(() => new Date() < new Date('2027-01-08T00:00:00+01:00'))

onMounted(async () => {
  await consulting.fetchSlots()
})
</script>

<style scoped>
.checkout-card {
  padding: 1.5rem;
  box-shadow:
    0px 4px 6px 1px rgba(0, 0, 0, 0.1),
    0px 2px 4px -1px rgba(0, 0, 0, 0.06);
}
</style>
