<script setup>
definePageMeta({
  layout: 'app',
})
useHead({
  title: '〇×ゲーム',
})

const winnerCount = useState('winnerCount', () => ({
  marubatsu: 0,
  oneStroke: 0,
}));

const field = ref([
  [null, null, null],
  [null, null, null],
  [null, null, null],
]);

const turn = ref(1);
const winner = ref("");
const intervalTime = 1000;
const remitTime = ref(10);
const interval = ref(0);

const countTrue = ref(0);
const countFalse = ref(0);
const countDraw = ref(0);

const currentPlayerLabel = computed(() => {
  return turn.value % 2 === 1 ? "〇" : "×";
});

onMounted(() => {
  timeoutCheck();
});

const timeoutCheck = () => {
  interval.value = setInterval(() => {
    remitTime.value--;
    if (remitTime.value <= 0) {
      clearInterval(interval.value);
      winner.value = turn.value % 2 === 1 ? false : true;
      if (winner.value === true) {
        winnerCount.value.marubatsu++;
      }
      countUp();
      return;
    }
  }, intervalTime);
}

const timeoutCheckReset = () => {
  remitTime.value = 10;
  clearInterval(interval.value)
  timeoutCheck();
}

const lineCheck = (a, b, c) => {
  return a !== null && a === b && b === c;
};

const checkWin = (i, j) => {
  const f = field.value;
  if (lineCheck(f[i][0], f[i][1], f[i][2])) {
    return true;
  } else if (lineCheck(f[0][j], f[1][j], f[2][j])) {
    return true;
  } else if (lineCheck(f[0][0], f[1][1], f[2][2])) {
    return true;
  } else if (lineCheck(f[0][2], f[1][1], f[2][0])) {
    return true;
  } else {
    return false;
  }
};

const checkDraw = (i, j) => {
  const allField = field.value.flat();
  return allField.every(cell => cell !== null);
};


const winnerComment = computed(() => {
 if (winner.value === true) {
   return "〇の勝ち";
 } else if (winner.value === false) {
   return "×の勝ち";
 } else if (winner.value === "draw") {
   return "引き分け";
 } else {
   return "";
 }
});

const marubatu = (i, j) => {
  if (field.value[i][j] !== null) return;
  if (winner.value !== '') return;
  field.value[i][j] = turn.value % 2 === 1 ? true : false; // マス目に〇か×かを表示する
  if (checkWin(i, j)) { //勝ち負けが決まったかどうかをチェックする
    winner.value = turn.value % 2 === 1 ? true : false; //どちらが勝ったかを判断する
    if (winner.value === true) {
      winnerCount.value.marubatsu++;
    }
    clearInterval(interval.value) //タイムアウトを停止する
    countUp(); //勝ちの回数をカウントする
    return;
  } else if(checkDraw(i, j)) {
    winner.value = "draw";
    clearInterval(interval.value)
    countUp();
    return;
  }
  turn.value++;
  timeoutCheckReset();
};

const countUp = () => {
  if(winner.value === true) {
    countTrue.value++;
  } else if(winner.value === false) {
    countFalse.value++;
  } else if(winner.value === "draw") {
    countDraw.value++;
  }
};



const reset = () => {
  field.value = [
    [null, null, null],
    [null, null, null],
    [null, null, null],
  ];
  turn.value = 1;
  winner.value = '';
  timeoutCheckReset();
};

</script>

<template>
  <div class="container">
    <h1>〇×ゲーム</h1>
      <h2 class="time-text">残り時間: {{ remitTime }}秒</h2>
      <h2 v-if="winner === ''" class="player-text">{{ currentPlayerLabel }}の番だよ〜</h2>
      <h2 v-else class="winner-text">{{ winnerComment }}</h2>

      <MarubatusLayout :field="field" @marubatu="marubatu" />

     <CommonsResetButton @reset="reset" @test="test" />

    <MarubatusVictoryOrDefeat 
      :countTrue="countTrue" 
      :countFalse="countFalse" 
      :countDraw="countDraw" 
      />

  </div>
  <CommonsWinnerCount />
</template>

<style scoped>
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
  margin-bottom: 20px;
  color: #006d12;
  border-bottom: 2px solid #3e5241;
 }
 h2 {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 10px;
 }
 .time-text {
  color: #0f532e;
  border: 2px solid #306849;
  padding: 5px 10px;
  border-radius: 5px;
  background-color: #dfeb72;
 }
 .player-text {
  margin: 30px 0 15px 0;
  color: #4a7e61;
  padding: 5px 10px;
  font-weight: bold;
 }
 .winner-text {
  margin: 30px 0 15px 0;
  color: #fc9803;
  padding: 5px 10px;
  font-weight: bold;
  border: 2px solid #faa506;
  border-radius: 10px;
 }
</style>
