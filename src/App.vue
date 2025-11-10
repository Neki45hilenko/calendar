<script setup lang="ts">
import { ref } from "vue";
import Calendar from "./components/Calendar.vue";

const selectedDate = ref<Date | null>(null);
const locale = ref<"ru" | "en">("ru");

function handleLocaleChange(newLocale: "ru" | "en") {
  locale.value = newLocale;
}
</script>

<template>
  <div class="container">
    <Calendar
      v-model="selectedDate"
      :locale="locale"
      @change-locale="handleLocaleChange"
    />
    <div v-if="selectedDate" class="selected-date">
      <span v-if="locale === 'ru'"
        >Выбранная дата: {{ selectedDate.toLocaleDateString("ru-RU") }}</span
      >
      <span v-else
        >Selected date: {{ selectedDate.toLocaleDateString("en-US") }}</span
      >
    </div>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
  margin-top: 32px;
}
.selected-date {
  color: #464040;
}
</style>
