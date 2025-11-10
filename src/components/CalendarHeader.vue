<script setup lang="ts">
import { defineProps, defineEmits } from "vue";
const props = defineProps<{ label: string; locale: "ru" | "en" }>();
defineEmits(["prev", "next", "change-locale"]);
</script>

<template>
  <div class="calendar-header">
    <button @click="$emit('prev')"><</button>
    <span class="calendar-label">{{ label }}</span>
    <button @click="$emit('next')">></button>
    <div class="calendar-lang-switch">
      <button
        :class="{ active: locale === 'ru' }"
        @click="$emit('change-locale', 'ru')"
      >
        Рус
      </button>
      <button
        :class="{ active: locale === 'en' }"
        @click="$emit('change-locale', 'en')"
      >
        Eng
      </button>
    </div>
  </div>
</template>

<style scoped>
.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  gap: 8px;
}

.calendar-label {
  color: #5c5555;
}
.calendar-lang-switch {
  display: flex;
  gap: 4px;
}
.calendar-lang-switch button.active {
  font-weight: bold;
  text-decoration: underline;
}

button {
  color: #1976d2;
  background-color: #fff;
}
</style>
