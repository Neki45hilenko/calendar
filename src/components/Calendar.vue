<script setup lang="ts">
import { ref, computed, watch, defineProps, defineEmits } from "vue";
import CalendarHeader from "./CalendarHeader.vue";
import CalendarGrid from "./CalendarGrid.vue";
import { monthNames, weekdayNames } from "../constants/date-names";

const props = defineProps<{ modelValue: Date | null; locale: "ru" | "en" }>();
const emit = defineEmits(["update:modelValue", "change-locale"]);

const today = new Date();
const currentMonth = ref((props.modelValue || today).getMonth());
const currentYear = ref((props.modelValue || today).getFullYear());

const monthYearLabel = computed(
  () => `${monthNames[props.locale][currentMonth.value]} ${currentYear.value}`
);
const daysInMonth = computed(() => {
  const days = new Date(currentYear.value, currentMonth.value + 1, 0).getDate();
  return Array.from({ length: days }, (_, i) => i + 1);
});
const weekdays = computed(() => weekdayNames[props.locale]);
const blanks = computed(() => {
  const firstDay = new Date(currentYear.value, currentMonth.value, 1).getDay();
  let blanks = firstDay === 0 ? 6 : firstDay - 1;
  return Array.from({ length: blanks }, (_, i) => i);
});

watch(
  () => props.modelValue,
  (val) => {
    if (val) {
      currentMonth.value = val.getMonth();
      currentYear.value = val.getFullYear();
    }
  }
);

function prevMonth() {
  if (currentMonth.value === 0) {
    currentMonth.value = 11;
    currentYear.value--;
  } else {
    currentMonth.value--;
  }
}
function nextMonth() {
  if (currentMonth.value === 11) {
    currentMonth.value = 0;
    currentYear.value++;
  } else {
    currentMonth.value++;
  }
}
function selectDate(day: number) {
  const date = new Date(currentYear.value, currentMonth.value, day);
  emit("update:modelValue", date);
}
function isSelected(day: number) {
  if (!props.modelValue) return false;
  return (
    props.modelValue.getDate() === day &&
    props.modelValue.getMonth() === currentMonth.value &&
    props.modelValue.getFullYear() === currentYear.value
  );
}
function changeLocale(locale: "ru" | "en") {
  emit("change-locale", locale);
}
</script>

<template>
  <div class="calendar">
    <CalendarHeader
      :label="monthYearLabel"
      :locale="locale"
      @prev="prevMonth"
      @next="nextMonth"
      @change-locale="changeLocale"
    />
    <CalendarGrid
      :weekdays="weekdays"
      :blanks="blanks"
      :days-in-month="daysInMonth"
      :is-selected="isSelected"
      @select="selectDate"
    />
  </div>
</template>

<style scoped>
.calendar {
  width: 320px;
  border: 1px solid #ccc;
  border-radius: 8px;
  padding: 16px;
  background: #fff;
}
</style>
