<script setup lang="ts">
const phases = ['Inhale', 'Hold', 'Exhale', 'Hold'] as const

const isActive = ref(false)
const currentPhaseIndex = ref(0)
const countdown = ref(4)
const phaseDuration = ref(4)

let intervalId: ReturnType<typeof setInterval> | null = null

const currentPhase = computed(() => phases[currentPhaseIndex.value])

const circleScale = computed(() => {
  const phase = currentPhase.value
  if (phase === 'Inhale') {
    return 1 + ((phaseDuration.value - countdown.value) / phaseDuration.value) * 0.5
  } else if (phase === 'Exhale') {
    return 1.5 - ((phaseDuration.value - countdown.value) / phaseDuration.value) * 0.5
  } else if (phase === 'Hold' && currentPhaseIndex.value === 1) {
    return 1.5
  }
  return 1
})

const startBreathing = () => {
  if (isActive.value) return

  isActive.value = true
  countdown.value = phaseDuration.value

  intervalId = setInterval(() => {
    countdown.value--

    if (countdown.value <= 0) {
      currentPhaseIndex.value = (currentPhaseIndex.value + 1) % phases.length
      countdown.value = phaseDuration.value
    }
  }, 1000)
}

const pauseBreathing = () => {
  isActive.value = false
  if (intervalId) {
    clearInterval(intervalId)
    intervalId = null
  }
}

const resetBreathing = () => {
  pauseBreathing()
  currentPhaseIndex.value = 0
  countdown.value = phaseDuration.value
}

onUnmounted(() => {
  if (intervalId) {
    clearInterval(intervalId)
  }
})
</script>

<template>
  <div class="flex flex-col items-center justify-center gap-8 py-12">
    <!-- Breathing Circle -->
    <div
      class="relative flex items-center justify-center"
      style="width: 300px; height: 300px;"
    >
      <div
        class="absolute rounded-full bg-primary-500/20 border-4 border-primary-500 transition-transform duration-1000 ease-in-out flex items-center justify-center"
        :style="{
          width: '200px',
          height: '200px',
          transform: `scale(${circleScale})`
        }"
      >
        <div class="text-center">
          <div class="text-2xl font-bold text-primary-600 dark:text-primary-400">
            {{ currentPhase }}
          </div>
          <div class="text-4xl font-bold text-gray-900 dark:text-white mt-2">
            {{ countdown }}
          </div>
        </div>
      </div>
    </div>

    <!-- Phase Indicator -->
    <div class="flex gap-2">
      <div
        v-for="(phase, index) in phases"
        :key="phase"
        class="px-3 py-1 rounded-full text-sm font-medium transition-colors"
        :class="index === currentPhaseIndex ? 'bg-primary-500 text-white' : 'bg-gray-200 dark:bg-gray-700 text-gray-600 dark:text-gray-400'"
      >
        {{ phase }}
      </div>
    </div>

    <!-- Controls -->
    <div class="flex gap-3">
      <UButton
        v-if="!isActive"
        icon="i-lucide-play"
        size="xl"
        color="primary"
        @click="startBreathing"
      >
        Start
      </UButton>
      <UButton
        v-else
        icon="i-lucide-pause"
        size="xl"
        color="primary"
        @click="pauseBreathing"
      >
        Pause
      </UButton>
      <UButton
        icon="i-lucide-rotate-ccw"
        size="xl"
        color="neutral"
        variant="outline"
        @click="resetBreathing"
      >
        Reset
      </UButton>
    </div>

    <!-- Duration Control -->
    <div class="flex items-center gap-4">
      <label class="text-sm font-medium text-gray-700 dark:text-gray-300">
        Phase Duration:
      </label>
      <div class="flex items-center gap-2">
        <UButton
          icon="i-lucide-minus"
          size="sm"
          color="neutral"
          variant="outline"
          :disabled="isActive || phaseDuration <= 2"
          @click="phaseDuration = Math.max(2, phaseDuration - 1); if (!isActive) countdown = phaseDuration"
        />
        <span class="text-lg font-semibold min-w-12 text-center">
          {{ phaseDuration }}s
        </span>
        <UButton
          icon="i-lucide-plus"
          size="sm"
          color="neutral"
          variant="outline"
          :disabled="isActive || phaseDuration >= 10"
          @click="phaseDuration = Math.min(10, phaseDuration + 1); if (!isActive) countdown = phaseDuration"
        />
      </div>
    </div>
  </div>
</template>
