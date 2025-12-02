<script setup lang="ts">
const props = defineProps<{
  isWin: boolean;
  isGameOver: boolean;
}>();

const emit = defineEmits<{
  (e: "reset"): void;
}>();

const handleReset = () => {
  emit("reset");
};
</script>

<template>
  <transition name="fade">
    <div v-if="isWin || isGameOver" class="modal-background">
      <div class="modal-content">
        <h2 v-if="isWin">クリア！</h2>
        <h2 v-else-if="isGameOver">ゲームオーバー</h2>
        <button @click="handleReset" class="modal-close-btn">×</button>
      </div>
    </div>
  </transition>
</template>

<style scoped>
.modal-background {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
}
.modal-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background-color: #dbe2b3e7;
  padding: 20px;
  border-radius: 10px;
  width: 300px;
  height: 250px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}
.modal-content h2 {
  font-size: 24px;
  margin-bottom: 20px;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
.modal-close-btn {
  position: absolute;
  top: 0;
  right: 0;
  width: 50px;
  height: 50px;
  border: 1px solid #ccc;
  border-radius: 50px;
  margin-top: 10px;
  margin-right: 10px;
}
</style>