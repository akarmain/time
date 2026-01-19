<!-- file: pages/components/SettingsExtra.vue -->
<template>
  <div class="space-y-4">
    <div>
      <label class="block font-medium mb-1">Подпись снизу:</label>
      <input
          type="text"
          class="border rounded px-3 py-2 w-full"
          placeholder="Любая подпись под датой"
          :value="additionalLabel"
          @input="(e) => onSetAdditionalLabel(e.target.value)"
      />
    </div>
    <div>
      <label class="block font-medium mb-1">Название мероприятия:</label>
      <input
          type="text"
          class="border rounded px-3 py-2 w-full opacity-80"
          placeholder="Например, День рождения"
          :value="eventTitle"
          @input="(e) => onSetEventTitle(e.target.value)"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  additionalLabel: string,
  onSetAdditionalLabel: (val: string) => void,
  eventTitle: string,
  onSetEventTitle: (val: string) => void
}>()
</script>
