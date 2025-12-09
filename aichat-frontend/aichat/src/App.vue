<template>
  <router-view />
</template>

<script setup>
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body, #app {
  width: 100%;
  height: 100%;
}

/* 防止页面在临界宽度时水平滚动或回弹 */
body {
  min-width: 360px; /* 最小可视宽度，按需调整 */
  overflow-x: hidden; /* 若仍有横向滚动，可临时改为 auto */
}

/* 重要：覆盖 main.css 中的样式 */
#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  width: 100% !important;
  max-width: none !important;
  min-height: 100vh;
  margin: 0 !important;
  padding: 0 !important;
}
</style>