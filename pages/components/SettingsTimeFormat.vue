<!-- file: pages/components/SettingsTimeFormat.vue -->
<template>
  <div class="space-y-4">
    <div>
      <label class="block font-medium">Формат времени:</label>
      <select
          class="border rounded px-3 py-2 mt-1 w-full"
          :value="timeFormat"
          @change="(e) => onSetTimeFormat(e.target.value)"
      >
        <option value="24h">24 часа</option>
        <option value="12h">12 часов (AM/PM)</option>
        <option value="unix">Unix time (секунды)</option>
      </select>
    </div>

    <div>
      <label class="block font-medium">Часовой пояс:</label>
      <select
          class="border rounded px-3 py-2 mt-1 w-full"
          :value="userTimeZone"
          @change="(e) => onSetTimeZone(e.target.value)"
      >
        <option
            v-for="tz in timeZones"
            :key="tz"
            :value="tz"
        >
          {{ tz }}
        </option>
      </select>
    </div>
  </div>
</template>

<script setup lang="ts">
const timeZones = [
  'UTC',
  'Europe/Moscow',
  'Asia/Tokyo',
  'America/New_York',
  'Europe/Berlin',
  'Asia/Dubai',
  'Australia/Sydney'
]

defineProps<{
  timeFormat: '12h' | '24h' | 'unix',
  onSetTimeFormat: (val: '12h' | '24h' | 'unix') => void,
  userTimeZone: string,
  onSetTimeZone: (val: string) => void
}>()
</script>
