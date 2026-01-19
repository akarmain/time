<!-- file: components/SettingsPosition.vue -->
<template>
  <div class="space-y-2">
    <label class="block font-medium">Расположение:</label>
    <select
        class="border rounded px-3 py-2 mt-1 w-full"
        :value="timePosition"
        @change="(e) => onSetTimePosition(e.target.value)"
    >
      <option
          v-for="pos in positions"
          :key="pos.value"
          :value="pos.value"
      >
        {{ pos.label }}
      </option>
    </select>
  </div>
</template>

<script setup lang="ts">
const positions = [
  { label: 'По центру', value: 'center' },
  { label: 'Слева', value: 'left' },
  { label: 'Справа', value: 'right' },
  { label: 'Сверху', value: 'top' },
  { label: 'Снизу', value: 'bottom' },
  { label: 'Вверху справа', value: 'top-right' }
]

defineProps<{
  timePosition: 'left' | 'right' | 'top' | 'bottom' | 'center' | 'top-right',
  onSetTimePosition: (val: 'left'|'right'|'top'|'bottom'|'center'|'top-right') => void
}>()
</script>
