<template>
  <div class="hello">
    <h1>{{ greeting }}</h1>
    <p>Welcome to your Vue.js app!</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      greeting: 'Hello World!'
    };
  }
};
</script>

<style scoped>
.hello {
  text-align: center;
  margin-top: 20px;
}
</style>