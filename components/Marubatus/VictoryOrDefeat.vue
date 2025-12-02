<script setup>
defineProps({
    countTrue: {
        type: Number,
        required: true,
    },
    countFalse: {
        type: Number,
        required: true,
    },
    countDraw: {
        type: Number,
        required: true,
    },
});
</script>

<template>
    <div class="count">
        <p :class="countTrue > countFalse ? 'win' : 'lose'">〇の勝ち:{{ countTrue }}回</p>
        <p :class="countFalse > countTrue ? 'win' : 'lose'">×の勝ち:{{ countFalse }}回</p>
        <p :class="countDraw > 0 ? 'draw' : 'lose'">引き分け:{{ countDraw }}回</p>
    </div>
</template>

<style scoped>
.count {
    font-size: 20px;
    margin-top: 20px;
    color: #006d12;
    padding: 10px 20px;
    border-radius: 5px;
}
.count-text {
    margin-bottom: 10px;
}
</style>