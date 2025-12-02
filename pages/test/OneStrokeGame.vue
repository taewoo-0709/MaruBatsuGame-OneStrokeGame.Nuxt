<script lang="ts" setup>

definePageMeta({
  layout: 'app',
})
useHead({
  title: '一筆書きゲーム',
})
const winnerCount = useState('winnerCount', () => ({
  marubatsu: 0,
  oneStroke: 0,
}));

const BOARD_SIZE = 9;
const totalCells = BOARD_SIZE * BOARD_SIZE;
const OBSTACLE_COUNT = Math.floor(totalCells * 0.1);
const WALKABLE_CELLS = totalCells - OBSTACLE_COUNT;

const createBoard = () =>
  Array.from({ length: BOARD_SIZE }, () =>
    Array.from({ length: BOARD_SIZE }, () => ({
      visited: false,
      obstacle: false,
    }))
  );

const board = ref(createBoard());

const currentRow = ref(0);
const currentCol = ref(0);
const visitedCells = ref(1);
const isWin = ref(false);
const isGameOver = ref(false);

const isHitObstacle = ref(false);

const displayBoard = (i, j) => {
  return "";
};

const createObstacles = () => {
  let count = 0;

  while (count < OBSTACLE_COUNT) {
    const row = Math.floor(Math.random() * BOARD_SIZE);
    const col = Math.floor(Math.random() * BOARD_SIZE);

    if (row === currentRow.value && col === currentCol.value) continue;

    const cell = board.value[row][col];

    if (!cell.obstacle) {
      cell.obstacle = true;
      count++;
    }
  }
};

onMounted(() => {
  createObstacles();
  const currentCell = board.value[currentRow.value][currentCol.value];
  currentCell.visited = true;
});


const move = (i, j) => {
  if (isGameOver.value || isWin.value) { //ゲームが終了しているかどうかをチェックする
    return;
  }

  if (isHitObstacle.value) { //障害物に当たったかどうかをチェックする
    isHitObstacle.value = false; //障害物に当たったことをリセットする
    return;
  }

  const nextRow = currentRow.value + i;
  const nextCol = currentCol.value + j;

  if ( //次のマスが盤面外かどうかをチェックする
    nextRow < 0 ||
    nextRow >= BOARD_SIZE ||
    nextCol < 0 ||
    nextCol >= BOARD_SIZE
  ) {
    return;
  }

  const nextCell = board.value[nextRow][nextCol];

  if (nextCell.obstacle) { //障害物に当たったかどうかをチェックする
    isHitObstacle.value = true; //障害物に当たったことを設定する
    return;
  }

  if (nextCell.visited) { 
    isGameOver.value = true; //ゲームオーバーになったことを設定する
    return;
  }
  currentRow.value = nextRow;
  currentCol.value = nextCol;
  nextCell.visited = true;
  visitedCells.value++;

  if (visitedCells.value === WALKABLE_CELLS) { //すべてのマスを訪問したかどうかをチェックする(障害物を除いたマス数)
    isWin.value = true; //勝ったことを設定する
    if (isWin.value === true) { //勝ったかどうかをチェックする
      winnerCount.value.oneStroke++; //勝った回数をカウントする
    }
    return;
  }
};

const handleKeyDown = (event: any) => {
  const e = event as KeyboardEvent;
  if (isGameOver.value || isWin.value) return;
  switch (event.key) {
    case "ArrowUp":
      move(-1, 0);
      break;
    case "ArrowRight":
      move(0, 1);
      break;
    case "ArrowDown":
      move(1, 0);
      break;
    case "ArrowLeft":
      move(0, -1);
      break;
  }
};

onMounted(() => {
  window.addEventListener("keydown", handleKeyDown);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKeyDown);
});

const reset = () => {
  currentRow.value = 0;
  currentCol.value = 0;
  visitedCells.value = 1;
  isWin.value = false;
  isGameOver.value = false;
  isHitObstacle.value = false;
  board.value = createBoard();
  createObstacles();
  board.value[currentRow.value][currentCol.value].visited = true;
};
</script>

<template>
  <div class="container">
  <h1>一筆書きゲーム</h1>
  <div class="grid-container">
    <OneStrokeModalHitObstacleModal :visible="isHitObstacle" />

    <OneStrokeLayout
      :board="board"
      :currentRow="currentRow"
      :currentCol="currentCol"
      :displayBoard="displayBoard"
    />

    
  </div>

  <div class="control-wrapper">
    <OneStrokeButtonGameControls :disabled="isWin || isGameOver" @move="move" />
    <CommonsResetButton @reset="reset" />
  </div>
  <OneStrokeModalGameEndModal :isWin="isWin" :isGameOver="isGameOver" @reset="reset" />
  </div>
  <CommonsWinnerCount />
</template>

<style>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}
h1 {
  font-size: 30px;
  font-weight: bold;
  margin: 30px 0;
  color: #0e4e19;
}
.grid-container {
  position: relative;
}
.control-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-top: 16px;
  gap: 40px;
}
</style>