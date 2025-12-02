<script setup>
const emit = defineEmits(["reset"]);
const reset = () => {
    emit("reset");
};
</script>

<template>
  <button class="reset-btn" @click="$emit('reset')">リセット</button>
</template>

<style scoped>
.reset-btn {
  width: 100px;
  height: 50px;
  border: 1px solid #4c6b61;
  border-radius: 10px;
  padding: 10px;
  font-size: 16px;
  font-weight: bold;
  background-color: #81b3865d;
  cursor: pointer;
  margin-top: 20px;
}
</style>