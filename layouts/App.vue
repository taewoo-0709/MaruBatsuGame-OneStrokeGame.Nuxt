<template>
    <div class="layout">
      <div class="header">
        <h1><NuxtLink to="/test/MarubatsuGame">〇×ゲーム</NuxtLink></h1>
        <h1><NuxtLink to="/test/OneStrokeGame">一筆書きゲーム</NuxtLink></h1>
        <h1><NuxtLink to="/postcode">郵便番号から住所取得</NuxtLink></h1>
      </div>
      <slot />
    </div>
  </template>
  
  <style scoped>
  .layout {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  .header {
    display: flex;
    justify-content: center;
    gap: 20px;
    margin-top: 20px;
  }
  h1 {
    font-size: 20px;
    font-weight: bold;
    margin-bottom: 20px;
  }
  .router-link-active {
    color: #729177;
    border-bottom: 2px solid #3e5241;
  }
  </style>