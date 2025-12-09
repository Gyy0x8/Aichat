<template>
  <div class="home-wrapper">
    <div class="home-container">
      <h1 class="title">AI 脑筋急转弯</h1>
      <a-button type="primary" size="large" class="start-button" @click="startGame">
        开始游戏
      </a-button>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();

const startGame = () => {
  // 生成随机房间号
  const roomId = Math.floor(Math.random() * 1000000);
  router.push(`/chat/${roomId}`);
};
</script>

<style scoped>
/* 关键修改：当父容器是 grid（如 #app 在 >=1024px）时，
   让本组件根元素横跨两列，保证居中且占满整个宽度 */
.home-wrapper {
  width: 100%;
  /* 横跨父 grid 的所有列（如果父不是 grid，这也不会有害） */
  grid-column: 1 / -1;
  box-sizing: border-box;
}

/* 原有样式，保留并略微调整以适应更宽视口 */
.home-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh; /* 使用 min-height 更稳定 */
  background-color: #f0f2f5;
  padding: 2rem 1rem; /* 给出一些内边距，避免被父 padding 影响 */
}

.title {
  font-size: 48px;
  font-weight: bold;
  margin-bottom: 48px; /* 略小以适应中等视口 */
  color: #1890ff;
  text-align: center;
}

.start-button {
  width: 320px; /* 稍微缩小更自适应 */
  max-width: 80%;
  height: 64px;
  font-size: 22px;
  border-radius: 40px;
}

/* 响应式微调 */
@media (max-width: 800px) {
  .title { font-size: 32px; margin-bottom: 28px; }
  .start-button { height: 56px; font-size: 18px; }
}
</style>