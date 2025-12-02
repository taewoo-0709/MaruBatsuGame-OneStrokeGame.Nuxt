<script setup lang="ts">
const props = defineProps<{
  disabled: boolean;
}>();

const emit = defineEmits<{
  (e: "move", i: number, j: number): void;
}>();

const handleMove = (i: number, j: number) => {
  if (props.disabled) return;
  emit("move", i, j);
};
</script>

<template>
  <div class="move-button">
    <div class="center">
      <button @click="handleMove(-1, 0)" class="up">↑</button>
    </div>
    <div class="row">
      <button @click="handleMove(0, -1)" class="left">←</button>
      <button @click="handleMove(0, 1)" class="right">→</button>
    </div>
    <div class="center">
      <button @click="handleMove(1, 0)" class="down">↓</button>
    </div>
  </div>
</template>

<style scoped>
.move-button {
  display: inline-flex;
  flex-direction: column;
  align-items: center;
}

.move-button .row {
  display: flex;
  gap: 30px;
  border: none;
}

.move-button button {
  width: 40px;
  height: 40px;
  border: 2px solid #faf8f8;
  border-radius: 5px;
  background: #333;
  color: #fff;
  cursor: pointer;
}

</style>
