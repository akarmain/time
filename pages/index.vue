<template>
  <div
      class="relative w-full h-full overflow-hidden transition-colors duration-300"
      :class="pageThemeClass"
      :style="{ backgroundColor: customBackgroundColor || '' }"
      @mousemove="onUserInteraction"
      @keydown="onUserInteraction"
      @touchstart="onUserInteraction"
  >
    <!-- Кнопка «Настройки» -->
    <transition name="fade-btn">
      <button
          v-if="!showSettingsPanel && showSettingsButton"
          @click="openSettings"
          class="absolute top-4 left-4 w-12 h-12 flex items-center justify-center
               bg-gray-600 text-white hover:bg-gray-500
               rounded-lg shadow transition-colors z-30"
          title="Настройки"
      >
        <!-- Иконка шестерёнки -->
        <svg
            xmlns="http://www.w3.org/2000/svg"
            fill="none"
            viewBox="0 0 24 24"
            stroke="currentColor"
            class="w-6 h-6"
        >
          <path
              fill="currentColor"
              d="M19.14 12.94a7.67 7.67 0 00.06-.94c0-.32-.02-.63-.06-.94l2.03-1.58a.5.5 0 00.12-.64l-1.92-3.32a.5.5 0 00-.61-.22l-2.39.96a7.79 7.79 0 00-1.63-.94l-.36-2.54A.5.5 0 0014.4 2h-3.8a.5.5 0 00-.49.41l-.36 2.54c-.58.24-1.12.55-1.63.94l-2.4-.96a.5.5 0 00-.61.22l-1.92 3.32a.5.5 0 00.12.64l2.03 1.58c-.04.31-.06.62-.06.94 0 .32.02.63.06.94l-2.03 1.58a.5.5 0 00-.12.64l1.92 3.32c.14.25.44.34.61.22l2.4-.96c.51.39 1.05.7 1.63.94l.36 2.54c.06.26.27.41.49.41h3.8c.23 0 .44-.15.49-.41l.36-2.54c.58-.24 1.12-.55 1.63-.94l2.39.96c.22.09.47 0 .61-.22l1.92-3.32a.5.5 0 00-.12-.64l-2.03-1.58zM12 15a3 3 0 110-6 3 3 0 010 6z"
          />
        </svg>
      </button>
    </transition>

    <!-- Overlay -->
    <transition name="fade-overlay">
      <div
          v-if="showSettingsPanel"
          class="fixed inset-0 z-10"
          @click.self="closeSettings"
      ></div>
    </transition>

    <!-- Панель настроек -->
    <transition name="slide-down">
      <div
          v-if="showSettingsPanel"
          class="absolute left-0 right-0 z-20 border-b border-gray-300 overflow-auto"
          :class="panelClass"
          :style="{ top: '0', maxHeight: '300px' }"
      >
        <!-- Заголовок -->
        <div class="px-4 py-3 flex justify-between items-center border-b border-gray-200">
          <h2 class="text-xl font-bold">Настройки</h2>
          <button
              @click="closeSettings"
              class="text-gray-700 hover:text-red-500"
          >
            ✕
          </button>
        </div>

        <div class="px-4 py-3 flex flex-wrap gap-4">
          <!-- Цвет фона -->
          <div class="min-w-[80px] space-y-3">
            <div>
              <label class="block font-semibold mb-1">Цвет фона:</label>
              <div class="grid grid-cols-3 gap-1">
                <div
                    v-for="c in backgroundColors"
                    :key="c"
                    class="w-5 h-5 rounded-lg cursor-pointer border transition-transform duration-150"
                    :class="{
                    'border-2 border-white scale-110': customBackgroundColor === c,
                    'border-gray-300': customBackgroundColor !== c
                  }"
                    :style="{ backgroundColor: c }"
                    @click="setBackgroundColor(c)"
                ></div>
              </div>
            </div>
          </div>

          <!-- Цвет текста -->
          <div class="min-w-[80px] space-y-3">
            <div>
              <label class="block font-semibold mb-1">Цвет текста:</label>
              <div class="grid grid-cols-3 gap-1">
                <div
                    v-for="c in textColors"
                    :key="c"
                    class="w-5 h-5 rounded-lg cursor-pointer border transition-transform duration-150"
                    :class="{
                    'border-2 border-white scale-110': customTextColor === c,
                    'border-gray-300': customTextColor !== c
                  }"
                    :style="{ backgroundColor: c }"
                    @click="setTextColor(c)"
                ></div>
              </div>
            </div>
          </div>

          <!-- Шрифт, Размер -->
          <div class="min-w-[180px] space-y-3">
            <!-- Шрифт (возвращён старый стиль) -->
            <div>
              <label class="block font-semibold mb-1">Шрифт:</label>
              <select
                  class="block py-2.5 px-0 w-full text-sm bg-transparent border-0 border-b-2 border-gray-200 appearance-none
                       focus:outline-none focus:ring-0 focus:border-gray-200 peer"
                  :value="customFont"
                  @change="(e) => setFont(e.target.value)"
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

            <!-- Размер (ползунок) -->
            <div>
              <label class="block font-semibold mb-1">
                Размер ({{ sizeSlider }})
              </label>
              <div class="relative mb-6">
                <input
                    id="labels-range-input"
                    type="range"
                    :value="sizeSlider"
                    min="1"
                    max="50"
                    class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-blue-600
                         focus:outline-none focus:ring-2 focus:ring-blue-400"
                    @input="(e) => setSizeSlider(parseInt(e.target.value))"
                />
                <div class="flex justify-between text-xs text-gray-500 dark:text-gray-400 mt-1">
                  <span>1</span>
                  <span>50</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Формат времени, Часовой пояс, Название, Подпись -->
          <div class="min-w-[220px] space-y-3">
            <!-- Формат времени (возвращён старый стиль) -->
            <div class="w-full max-w-sm">
              <label for="time-format" class="block mb-2 text-sm font-semibold">
                Формат времени:
              </label>
              <select
                  id="time-format"
                  multiple
                  class="bg-white max-h-[78px] border border-gray-300 text-gray-900 text-sm rounded-lg
                       focus:ring-blue-500 focus:border-blue-500 block w-full p-2.5
                       dark:bg-white dark:border-gray-400 dark:placeholder-gray-600
                       dark:text-gray-900 dark:focus:ring-blue-500 dark:focus:border-blue-500"
                  @change="handleTimeFormatChange"
              >
                <option :selected="timeFormat === '24h'" value="24h">24 часа</option>
                <option :selected="timeFormat === '12h'" value="12h">12 часов (AM/PM)</option>
                <option :selected="timeFormat === 'unix'" value="unix">Unix (секунды)</option>
              </select>
            </div>

            <!-- Часовой пояс (возвращён старый стиль) -->
            <div>
              <label class="block font-semibold">Часовой пояс:</label>
              <select
                  class="block py-2.5 px-0 w-full text-sm bg-transparent border-0 border-b-2 border-gray-200 appearance-none
                       focus:outline-none focus:ring-0 focus:border-gray-200 peer"
                  :value="userTimeZone"
                  @change="(e) => setTimeZone(e.target.value)"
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

            <div class="min-w-[220px] space-y-3">
            <!-- Название -->
            <div>
              <label class="block font-semibold mb-1">Название:</label>
              <input
                  type="text"
                  class="border border-gray-300 rounded px-3 py-2 w-full
                       focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="Введите название"
                  :value="eventTitle"
                  @input="(e) => setEventTitle(e.target.value)"
              />
            </div>

            <!-- Подпись -->
            <div>
              <label class="block font-semibold mb-1">Подпись:</label>
              <input
                  type="text"
                  class="border border-gray-300 rounded px-3 py-2 w-full
                       focus:outline-none focus:ring-2 focus:ring-blue-500"
                  placeholder="Введите подпись"
                  :value="additionalLabel"
                  @input="(e) => setAdditionalLabel(e.target.value)"
              />
            </div>
          </div>
        </div>
      </div>
    </transition>

    <!-- Часы (под панелью) -->
    <div
        class="absolute left-0 right-0 bottom-0 flex flex-col items-center justify-center
             transition-all duration-300 z-0"
        :style="{ top: showSettingsPanel ? '300px' : '0' }"
    >
      <!-- Если unix -->
      <div
          v-if="timeFormat === 'unix'"
          class="font-bold text-center transition-all duration-200"
          :style="{
          fontSize: timeFontSize + 'px',
          fontFamily: customFont,
          color: customTextColor || ''
        }"
      >
        {{ unixEpoch }}
      </div>

      <!-- Иначе HH:MM:SS -->
      <div
          v-else
          class="font-bold text-center transition-all duration-200"
          :style="{
          fontSize: timeFontSize + 'px',
          fontFamily: customFont,
          color: customTextColor || ''
        }"
      >
        {{ timeString }}
      </div>

      <!-- Дата (если не unix) -->
      <div
          v-if="timeFormat !== 'unix'"
          class="mt-2 text-center transition-all duration-200"
          :style="{
          fontSize: dateFontSize + 'px',
          fontFamily: customFont,
          color: customTextColor || ''
        }"
      >
        {{ weekdayName }}, {{ dateNum }} {{ monthName }} {{ yearNum }}
      </div>

      <!-- Подпись снизу -->
      <div
          v-if="additionalLabel && timeFormat !== 'unix'"
          class="mt-1 max-w-[90%] break-words text-center transition-all duration-200"
          :style="{
          fontSize: labelFontSize + 'px',
          fontFamily: customFont,
          color: customTextColor || ''
        }"
      >
        {{ additionalLabel }}
      </div>

      <!-- Название события -->
      <div
          v-if="eventTitle && timeFormat !== 'unix'"
          class="mt-2 max-w-[90%] break-words text-center transition-all duration-200 opacity-70"
          :style="{
          fontSize: labelFontSize + 'px',
          fontFamily: customFont,
          color: customTextColor || ''
        }"
      >
        {{ eventTitle }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// Тема
const theme = ref<'system' | 'light' | 'dark'>('system')

// Цвет фона/текста
const customBackgroundColor = ref('')
const customTextColor = ref('')
// Шрифт
const customFont = ref('')
// Размер (1..50)
const sizeSlider = ref(25)

// Формат времени
const timeFormat = ref<'12h' | '24h' | 'unix'>('24h')
const userTimeZone = ref('Europe/Moscow')

// Дата/время
const hours = ref('00')
const minutes = ref('00')
const seconds = ref('00')
const weekdayName = ref('')
const dateNum = ref('')
const monthName = ref('')
const yearNum = ref('')
const unixEpoch = ref(0)

// Подписи
const additionalLabel = ref('')
const eventTitle = ref('')

// Логика настроек
const showSettingsButton = ref(true)
const showSettingsPanel = ref(false)
let inactivityTimer: number | undefined
const INACTIVITY_TIMEOUT = 5000

// Справочные данные
const daysOfWeek = [
  'Воскресенье','Понедельник','Вторник','Среда',
  'Четверг','Пятница','Суббота'
]
const months = [
  'января','февраля','марта','апреля','мая','июня',
  'июля','августа','сентября','октября','ноября','декабря'
]

// Цвета фона (пример)
const backgroundColors = [
  '#2b2d30','#FFFFFF','#00838F','#FF5252','#FF9800','#FFEB3B',
  '#4CAF50','#2196F3','#673AB7','#E040FB','#FF4081','#D32F2F',
  '#F57C00','#FBC02D','#388E3C','#1976D2','#5E35B1','#8E24AA'
]

// Цвета текста (пример)
const textColors = [
  '#FFFFFF','#2b2d30','#D32F2F','#F57C00','#FBC02D','#388E3C',
  '#1976D2','#5E35B1','#8E24AA','#00838F','#FF5252','#FF9800',
  '#FFEB3B','#4CAF50','#2196F3','#673AB7','#E040FB','#FF4081'
]

// Шрифты
const fonts = [
  { label: 'Системный (по умолчанию)', value: '' },
  { label: 'Arial', value: 'Arial, sans-serif' },
  { label: 'Times New Roman', value: '"Times New Roman", serif' },
  { label: 'Roboto', value: 'Roboto, sans-serif' },
  { label: 'Montserrat', value: 'Montserrat, sans-serif' }
]

// Часовые пояса
const timeZones = [
  'UTC','Europe/Moscow','Asia/Tokyo','America/New_York',
  'Europe/Berlin','Asia/Dubai','Australia/Sydney'
]

// Обработка клика по селекту «Формат времени»
function handleTimeFormatChange(e: Event) {
  timeFormat.value = (e.target as HTMLSelectElement).value as '12h'|'24h'|'unix'
}

// Открыть/закрыть панель
function openSettings() {
  showSettingsPanel.value = true
}
function closeSettings() {
  showSettingsPanel.value = false
}

// Таймер для скрытия кнопки «Настройки»
function onUserInteraction() {
  showSettingsButton.value = true
  if (inactivityTimer) clearTimeout(inactivityTimer)
  inactivityTimer = window.setTimeout(() => {
    showSettingsButton.value = false
  }, INACTIVITY_TIMEOUT)
}

// Получить время в TZ
function getTimeInTZ(tz: string): Date {
  const now = new Date()
  const localString = now.toLocaleString('en-US', { timeZone: tz })
  return new Date(localString)
}

// Обновляем время
function updateTime() {
  const nowTZ = getTimeInTZ(userTimeZone.value)
  if (timeFormat.value === 'unix') {
    unixEpoch.value = Math.floor(nowTZ.getTime() / 1000)
    return
  }
  let h = nowTZ.getHours()
  const m = nowTZ.getMinutes()
  const s = nowTZ.getSeconds()

  if (timeFormat.value === '12h') {
    const suffix = h >= 12 ? 'PM' : 'AM'
    h = h % 12
    if (h === 0) h = 12
    hours.value = String(h).padStart(2, '0') + ' ' + suffix
  } else {
    hours.value = String(h).padStart(2, '0')
  }
  minutes.value = String(m).padStart(2, '0')
  seconds.value = String(s).padStart(2, '0')

  const day = nowTZ.getDay()
  const d = nowTZ.getDate()
  const mon = nowTZ.getMonth()
  const y = nowTZ.getFullYear()

  weekdayName.value = daysOfWeek[day]
  dateNum.value = String(d)
  monthName.value = months[mon]
  yearNum.value = String(y)
}

// Методы установки
function setBackgroundColor(c: string) {
  customBackgroundColor.value = c
}
function setTextColor(c: string) {
  customTextColor.value = c
}
function setFont(f: string) {
  customFont.value = f
}
function setSizeSlider(n: number) {
  sizeSlider.value = n
}
function setTimeZone(tz: string) {
  userTimeZone.value = tz
}
function setAdditionalLabel(val: string) {
  additionalLabel.value = val
}
function setEventTitle(val: string) {
  eventTitle.value = val
}

// Вычислимые
const timeString = computed(() => {
  if (timeFormat.value === '12h') {
    const [hh, suffix] = hours.value.split(' ')
    return `${hh}:${minutes.value}:${seconds.value}${suffix ? ' ' + suffix : ''}`
  } else if (timeFormat.value === '24h') {
    return `${hours.value}:${minutes.value}:${seconds.value}`
  } else {
    return ''
  }
})

// Тема
const pageThemeClass = computed(() => {
  if (theme.value === 'dark') {
    return 'bg-gray-900 text-white'
  } else if (theme.value === 'light') {
    return 'bg-white text-gray-900'
  } else {
    return 'bg-white text-gray-900' // system => light
  }
})

// Размеры
const timeFontSize = computed(() => 10 * sizeSlider.value)
const dateFontSize = computed(() => timeFontSize.value * 0.4)
const labelFontSize = computed(() => timeFontSize.value * 0.3)

// Полупрозрачная панель (в зависимости от темы)
const panelClass = computed(() => {
  if (theme.value === 'dark') {
    return 'bg-gray-800/80 text-white'
  } else {
    return 'bg-white/80 text-gray-900'
  }
})

// Жизненный цикл
let intervalId: number | undefined
onMounted(() => {
  updateTime()
  intervalId = window.setInterval(updateTime, 1000)
  onUserInteraction()
})
onBeforeUnmount(() => {
  if (intervalId) clearInterval(intervalId)
  if (inactivityTimer) clearTimeout(inactivityTimer)
})
</script>

<style scoped>
/* Плавное появление/исчезновение кнопки */
.fade-btn-enter-active,
.fade-btn-leave-active {
  transition: opacity 0.4s ease;
}
.fade-btn-enter-from,
.fade-btn-leave-to {
  opacity: 0;
}

/* Плавный overlay */
.fade-overlay-enter-active,
.fade-overlay-leave-active {
  transition: opacity 0.3s ease;
}
.fade-overlay-enter-from,
.fade-overlay-leave-to {
  opacity: 0;
  background-color: rgba(0, 0, 0, 0);
}

/* Панель «выплывает» сверху (slide-down) */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: max-height 0.3s ease, opacity 0.3s ease;
}
.slide-down-enter-from,
.slide-down-leave-to {
  max-height: 0;
  opacity: 0;
}
</style>
