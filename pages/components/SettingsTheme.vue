<!-- file: pages/components/SettingsTheme.vue -->
<template>
  <div class="space-y-2">
    <label class="block font-medium">Тема приложения:</label>
    <div class="flex flex-col space-y-1">
      <label class="inline-flex items-center space-x-2">
        <input
            type="radio"
            name="theme"
            value="system"
            class="form-radio text-blue-600 h-4 w-4"
            :checked="theme === 'system'"
            @change="() => onSetTheme('system')"
        />
        <span>Системная (упрощённо = светлая)</span>
      </label>
      <label class="inline-flex items-center space-x-2">
        <input
            type="radio"
            name="theme"
            value="light"
            class="form-radio text-blue-600 h-4 w-4"
            :checked="theme === 'light'"
            @change="() => onSetTheme('light')"
        />
        <span>Светлая</span>
      </label>
      <label class="inline-flex items-center space-x-2">
        <input
            type="radio"
            name="theme"
            value="dark"
            class="form-radio text-blue-600 h-4 w-4"
            :checked="theme === 'dark'"
            @change="() => onSetTheme('dark')"
        />
        <span>Тёмная</span>
      </label>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  theme: 'system' | 'light' | 'dark',
  onSetTheme: (val: 'system' | 'light' | 'dark') => void
}>()
</script>
