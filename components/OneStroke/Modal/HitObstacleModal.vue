<script setup lang="ts">
const props = defineProps<{
  visible: boolean;
}>();
</script>

<template>
  <transition name="popup">
    <div v-if="visible" class="modal-hit-obstacle">
      <h2>障害物に当たった！</h2>
      <p>キーを押したら再開するよ！</p>
    </div>
  </transition>
</template>

<style scoped>
.modal-hit-obstacle {
  background-color: #eeff00ee;
  position: absolute;
  top: 40%;
  right: 30%;
  padding: 20px;
  width: 180px;
  height: 100px;
  flex-direction: column;
  display: flex;
  justify-content: center;
  align-items: center;
  clip-path: polygon(
    50% 0%,
    62% 8%,
    75% 5%,
    82% 18%,
    95% 20%,
    90% 35%,
    100% 50%,
    90% 65%,
    95% 80%,
    82% 82%,
    75% 95%,
    62% 92%,
    50% 100%,
    38% 92%,
    25% 95%,
    18% 82%,
    5% 80%,
    10% 65%,
    0% 50%,
    10% 35%,
    5% 20%,
    18% 18%,
    25% 5%,
    38% 8%
  );
}
.popup-enter-active,
.popup-leave-active {
  transition: all 0.2s ease-out;
}
.popup-enter-from,
.popup-leave-to {
  opacity: 0;
  transform: scale(0.1);
}
.modal-hit-obstacle h2 {
  font-size: 16px;
  margin: 0 0 4px;
}
.modal-hit-obstacle p {
  font-size: 12px;
  margin: 0;
}
</style>
