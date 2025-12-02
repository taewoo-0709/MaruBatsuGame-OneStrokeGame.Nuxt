<script setup lang="ts">
const props = defineProps<{
  board: Array<Array<{ visited: boolean; obstacle: boolean }>>;
  currentRow: number;
  currentCol: number;
  displayBoard: (i: number, j: number) => string;
}>();
</script>

<template>
  <div v-for="(row, i) in board" :key="i" class="row">
    <div
      v-for="(col, j) in row"
      :key="j"
      class="col"
      :class="{
        active: board[i][j].visited,
        obstacle: board[i][j].obstacle,
        current: currentRow === i && currentCol === j,
      }"
    >
      {{ displayBoard ? displayBoard(i, j) : "" }}
    </div>
  </div>
</template>

<style scoped>
.row {
  display: flex;
  justify-content: center;
}
.col {
  display: flex;
  width: 50px;
  height: 50px;
  border: 1px solid #000;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  transition: background-color 0.2s ease, transform 0.12s ease;
}
.col.active {
  background-color: #a4eca136;
  color: #fff;
  transform: scale(0.95);
}
.col.obstacle {
  background-color: #74b67f;
}
.col.current {
  outline: 2px solid #006311b2;
  outline-offset: -2px;
}
</style>
