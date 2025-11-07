<script setup lang="ts">
import { computed, onMounted, reactive, toRefs, watch } from 'vue'

type LocaleKey = 'en' | 'ru'

const props = defineProps<{
    /** Optional initial date in "YYYY-MM-DD" format */
    date?: string
    /** Optional initial locale */
    locale?: LocaleKey
}>()

const emit = defineEmits<{
    /** Fires when a day is clicked, emits selected date in YYYY-MM-DD */
    (e: 'select', value: string): void
}>()

const locales: Record<LocaleKey, { months: string[]; days: string[] }> = {
    en: {
        months: [
            'January', 'February', 'March', 'April', 'May', 'June',
            'July', 'August', 'September', 'October', 'November', 'December'
        ],
        days: ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat']
    },
    ru: {
        months: [
            'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
            'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
        ],
        days: ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб']
    }
}

function parseISODate(iso?: string): Date {
    if (!iso) return new Date()
    const [y, m, d] = iso.split('-').map(Number)
    if (!y || !m || !d) return new Date()
    return new Date(y, m - 1, d)
}

function toISO(y: number, mZeroBased: number, d: number): string {
    const mm = String(mZeroBased + 1).padStart(2, '0')
    const dd = String(d).padStart(2, '0')
    return `${y}-${mm}-${dd}`
}

const state = reactive({
    currentYear: 0,
    currentMonth: 0, // 0-11
    selectedDay: 0,
    selectedISO: '',
    selectedLocale: (props.locale ?? 'en') as LocaleKey
})

function setFromDate(date: Date) {
    state.currentYear = date.getFullYear()
    state.currentMonth = date.getMonth()
    state.selectedDay = date.getDate()
    state.selectedISO = toISO(state.currentYear, state.currentMonth, state.selectedDay)
}

onMounted(() => {
    setFromDate(parseISODate(props.date))
})

watch(() => props.date, (val) => {
    if (val) setFromDate(parseISODate(val))
})

const monthLabel = computed(() => `${locales[state.selectedLocale].months[state.currentMonth]} ${state.currentYear}`)

const daysOfWeek = computed(() => locales[state.selectedLocale].days)

const daysGrid = computed(() => {
    const firstDayIndex = new Date(state.currentYear, state.currentMonth, 1).getDay()
    const daysInMonth = new Date(state.currentYear, state.currentMonth + 1, 0).getDate()

    const cells: Array<{ day?: number; isToday: boolean; isSelected: boolean }> = []
    for (let i = 0; i < firstDayIndex; i++) cells.push({ isToday: false, isSelected: false })
    for (let d = 1; d <= daysInMonth; d++) {
        const isToday = (() => {
            const now = new Date()
            return (
                d === now.getDate() &&
                state.currentMonth === now.getMonth() &&
                state.currentYear === now.getFullYear()
            )
        })()
        const isSelected = d === state.selectedDay && state.selectedISO === toISO(state.currentYear, state.currentMonth, d)
        cells.push({ day: d, isToday, isSelected })
    }
    return cells
})

function prevMonth() {
    const date = new Date(state.currentYear, state.currentMonth - 1, 1)
    state.currentYear = date.getFullYear()
    state.currentMonth = date.getMonth()
}

function nextMonth() {
    const date = new Date(state.currentYear, state.currentMonth + 1, 1)
    state.currentYear = date.getFullYear()
    state.currentMonth = date.getMonth()
}

function onSelect(day: number | undefined) {
    if (!day) return
    state.selectedDay = day
    state.selectedISO = toISO(state.currentYear, state.currentMonth, day)
    emit('select', state.selectedISO)
}

const { currentMonth, currentYear, selectedDay, selectedISO, selectedLocale } = toRefs(state)
</script>

<template>
    <div class="datepicker">
        <div class="dp-header">
            <button class="nav" @click="prevMonth">◀</button>
            <div class="title">{{ monthLabel }}</div>
            <button class="nav" @click="nextMonth">▶</button>
        </div>
        <div class="dp-toolbar">
            <label>
                <span style="margin-right:6px;">Lang:</span>
                <select v-model="selectedLocale">
                    <option value="en">English</option>
                    <option value="ru">Русский</option>
                </select>
            </label>
        </div>
        <div class="grid">
            <div class="dow" v-for="d in daysOfWeek" :key="d">{{ d }}</div>
            <button
                v-for="(cell, i) in daysGrid"
                :key="i"
                class="cell"
                :class="{ today: cell.isToday, selected: cell.isSelected, empty: !cell.day }"
                :disabled="!cell.day"
                @click="onSelect(cell.day)"
            >
                {{ cell.day || '' }}
            </button>
        </div>
        <div class="dp-footer">
            <span>Selected:</span>
            <strong style="margin-left:6px;">{{ selectedISO }}</strong>
        </div>
    </div>
    
</template>

<style scoped>
.datepicker {
    width: 320px;
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 8px;
    background: #fff;
    font-family: system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, 'Helvetica Neue', Arial;
}
.dp-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 6px;
}
.title {
    font-weight: 600;
}
.nav {
    border: 1px solid #ccc;
    background: #f7f7f7;
    border-radius: 3px;
    width: 28px;
    height: 28px;
    cursor: pointer;
}
.dp-toolbar {
    display: flex;
    justify-content: flex-end;
    margin-bottom: 6px;
}
.grid {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 4px;
}
.dow {
    text-align: center;
    font-size: 12px;
    color: #666;
}
.cell {
    height: 32px;
    border: 1px solid #e1e1e1;
    background: #fff;
    border-radius: 3px;
    cursor: pointer;
}
.cell.empty {
    background: transparent;
    border: 1px solid transparent;
    cursor: default;
}
.cell.today {
    box-shadow: 0 0 0 2px #4dabf7 inset;
}
.cell.selected {
    background: #e7f5ff;
    border-color: #74c0fc;
}
.dp-footer {
    margin-top: 8px;
    font-size: 12px;
}
</style>

