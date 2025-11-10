<script setup lang="ts">
import { defineProps, defineEmits } from "vue";
const props = defineProps<{
  weekdays: string[];
  blanks: number[];
  daysInMonth: number[];
  isSelected: (day: number) => boolean;
}>();
defineEmits(["select"]);
</script>

<template>
  <div class="calendar-grid">
    <div class="calendar-weekdays">
      <span v-for="day in weekdays" :key="day">{{ day }}</span>
    </div>
    <div class="calendar-days">
      <span
        v-for="blank in blanks"
        :key="'b' + blank"
        class="calendar-day blank"
      ></span>
      <span
        v-for="day in daysInMonth"
        :key="day"
        :class="['calendar-day', { selected: isSelected(day) }]"
        @click="$emit('select', day)"
      >
        {{ day }}
      </span>
    </div>
  </div>
</template>

<style scoped>
.calendar-grid {
  display: flex;
  flex-direction: column;
}
.calendar-weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  padding: 8px 0;
  margin-left: 14px;
  gap: 20px;
  color: #888;
  font-size: 14px;
}
.calendar-days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}
.calendar-day {
  padding: 8px 0;
  text-align: center;
  cursor: pointer;
  border-radius: 4px;
  transition: background 0.2s;
  color: #1976d2;
}
.calendar-day.selected {
  background: #1976d2;
  color: #fff;
}
.calendar-day.blank {
  background: transparent;
  cursor: default;
}
</style>
