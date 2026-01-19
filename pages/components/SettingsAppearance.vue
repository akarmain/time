<template>
  <div class="space-y-4">
    <!-- Цвет фона -->
    <div>
      <label class="block font-medium mb-2">Цвет фона:</label>
      <div class="flex flex-wrap gap-2">
        <div
            v-for="c in backgroundColors"
            :key="c"
            class="w-8 h-8 rounded-full cursor-pointer border-2 border-white shadow"
            :style="{ backgroundColor: c }"
            @click="() => onSetBackgroundColor(c)"
        ></div>
      </div>
      <p class="text-sm text-gray-600 mt-1">
        Текущий фон:
        <span class="font-semibold">
          {{ customBackgroundColor || 'по умолчанию' }}
        </span>
      </p>
    </div>

    <!-- Цвет текста (циферблат) -->
    <div>
      <label class="block font-medium mb-1">Цвет текста (циферблат):</label>
      <div class="flex flex-wrap gap-2">
        <div
            v-for="c in textColors"
            :key="c"
            class="w-8 h-8 rounded-full cursor-pointer border-2 border-white shadow"
            :style="{ backgroundColor: c }"
            @click="() => onSetTextColor(c)"
        ></div>
      </div>
      <p class="text-sm text-gray-600 mt-1">
        Текущий цвет текста:
        <span class="font-semibold">
          {{ customTextColor || 'по умолчанию' }}
        </span>
      </p>
    </div>

    <!-- Шрифт -->
    <div>
      <label class="block font-medium mb-1">Шрифт:</label>
      <select
          class="border rounded px-3 py-2 mt-1 w-full"
          :value="customFont"
          @change="(e) => onSetFont(e.target.value)"
      >
        <option
            v-for="f in fonts"
            :key="f.value"
            :value="f.value"
        >
          {{ f.label }}
        </option>
      </select>
    </div>

    <!-- Ползунок размера -->
    <div>
      <label class="block font-medium mb-1">
        Размер ({{ sizeSlider }})
      </label>
      <input
          type="range"
          min="1"
          max="50"
          class="w-full"
          :value="sizeSlider"
          @input="(e) => onSetSizeSlider(parseInt(e.target.value))"
      />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  theme: 'system' | 'light' | 'dark',
  customBackgroundColor: string,
  onSetBackgroundColor: (color: string) => void,
  customTextColor: string,
  onSetTextColor: (color: string) => void,
  customFont: string,
  onSetFont: (val: string) => void,
  sizeSlider: number,
  onSetSizeSlider: (val: number) => void
}>()

/**
 * Мягкие/пастельные фоны для «light»
 */
const lightBackgrounds = [
  '#FDE2E4','#FFF1E6','#FAE1DD','#E2ECE9',
  '#FCE1F3','#E4D8F0','#E8EAE6','#FFFBEA'
]

/**
 * Тёмные фоны для «dark»
 */
const darkBackgrounds = [
  '#2F2F2F','#3B3941','#42414D','#4E4D59',
  '#222222','#1B1B1B','#373737','#000000'
]

/**
 * Тёмные цвета (для текста при light)
 * + обязательно белый/чёрный
 */
const darkTextColors = [
  '#000000','#333333','#555555','#777777',
  '#9E9E9E','#FFFFFF'
]

/**
 * Мягкие/яркие цвета для текста при «dark»
 * + чёрный/белый
 */
const brightTextColors = [
  '#F8BBD0','#B39DDB','#80DEEA','#C5E1A5',
  '#FFF59D','#FFCCBC','#000000','#FFFFFF'
]

/**
 * Если тема = dark -> darkBackgrounds + brightTextColors
 * Иначе (light/system) -> lightBackgrounds + darkTextColors
 */
const backgroundColors = computed(() => {
  if (props.theme === 'dark') {
    return darkBackgrounds
  } else {
    // light / system
    return lightBackgrounds
  }
})

const textColors = computed(() => {
  if (props.theme === 'dark') {
    return brightTextColors
  } else {
    return darkTextColors
  }
})

// Список шрифтов
const fonts = [
  { label: 'Системный (по умолчанию)', value: '' },
  { label: 'Arial', value: 'Arial, sans-serif' },
  { label: 'Times New Roman', value: '"Times New Roman", serif' },
  { label: 'Roboto', value: 'Roboto, sans-serif' },
  { label: 'Montserrat', value: 'Montserrat, sans-serif' }
]
</script>
