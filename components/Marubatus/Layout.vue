<script setup>
defineProps({
  field: {
    type: Array,
    required: true,
  },

});
const emit = defineEmits(["marubatu"]);
const marubatu = (i, j) => {
  emit("marubatu", i, j);
};

const displayCell = (cell) => {
 return cell === true ? "〇" : cell === false ? "×" : "";
};
</script>

<template>
  <div class="grid">
    <div v-for="(row, i) in field" :key="i" class="row">
      <div
        v-for="(cell, j) in row"
        :key="j"
        :style="{ color: cell === true ? 'red' : cell === false ? 'blue' : 'black', fontSize: '50px' }"
        @click="marubatu(i, j)"
        class="cell"
      >
      {{ displayCell(cell) }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.row {
  display: flex;
  justify-content: center;
}
.cell {
  display: flex;
  width: 100px;
  height: 100px;
  border: 1px solid #000;
  align-items: center;
  justify-content: center;
  font-size: 24px
}
</style>