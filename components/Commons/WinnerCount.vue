<script setup>
const winnerCount = useState('winnerCount', () => ({
    marubatsu: 0,
    oneStroke: 0,
}));
</script>

<template>
  <div class="winner-count">
    <h1>〇×ゲーム:{{ winnerCount.marubatsu }}回勝利</h1>
    <h1>一筆書きゲーム:{{ winnerCount.oneStroke }}回勝利</h1>
  </div>
</template>

<style scoped>
.winner-count {
  font-size: 16px;
  margin-top: 20px;
}
</style>