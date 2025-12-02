<script setup>
definePageMeta({
  layout: "app",
});
useHead({
  title: "郵便番号から住所取得",
});
const postcode = ref("");
const address = ref("");

// {
//     data: [],
//     status: '',
//     error: '',
//     refresh: '',
//     clear: ''
// }

const getAddress = async () => {
  const response = await useFetch(
    `https://jp-postal-code-api.ttskch.com/api/v1/${postcode.value}.json`
  );
  const ja = response.data.value.addresses[0].ja;
  address.value = ja.prefecture + ja.address1 + ja.address2;
};
</script>

<template>
  <div class="container">
    <h1>郵便番号から住所取得</h1>
    <input type="text" v-model="postcode" class="postcode-input" />
    <button @click="getAddress" class="get-address-button">住所取得</button>
    {{ postcode }}
    {{ address }}
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  margin-top: 20px;
}
.postcode-input {
  width: 200px;
  height: 30px;
  font-size: 16px;
  padding: 0 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}
.get-address-button {
  width: 100px;
  height: 30px;
  font-size: 16px;
  padding: 0 10px;
  border: 1px solid #9cb338;
  border-radius: 5px;
  margin-left: 10px;
}
</style>
