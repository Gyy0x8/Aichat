
<template>
  <div class="chat-container">
    <!-- 侧边栏 -->
    <div class="sidebar">
      <div class="sidebar-header">历史对话</div>
      <div class="room-list">
        <div 
          v-for="room in roomList" 
          :key="room.id"
          class="room-item"
          :class="{ active: room.id === currentRoomId }"
          @click="switchRoom(room.id)"
        >
          对话 {{ room.id }}
        </div>
      </div>
    </div>

    <!-- 主聊天区域 -->
    <div class="main-content">
      <!-- 顶部房间号 -->
      <div class="header">
        <h2>AI 脑筋急转弯</h2>
        <div class="room-id">房间号: {{ currentRoomId }}</div>
      </div>

      <!-- 聊天消息区域 -->
      <div class="chat-area" ref="chatAreaRef">
        <div 
          v-for="(message, index) in messages" 
          :key="index"
          :class="['message-wrapper', message.role === 'user' ? 'user-message' : 'ai-message']"
        >
          <div class="avatar">
            <img :src="message.role === 'user' ? userAvatar : aiAvatar" alt="avatar" />
          </div>
          <div class="message-bubble">
            {{ message.content }}
          </div>
        </div>
        <div v-if="loading" class="message-wrapper ai-message">
          <div class="avatar">
            <img :src="aiAvatar" alt="avatar" />
          </div>
          <div class="message-bubble">
            <a-spin size="small" />
          </div>
        </div>
      </div>

      <!-- 底部操作区 -->
      <div class="input-area">
        <div class="action-buttons">
          <a-button 
            type="primary" 
            @click="startGame" 
            :disabled="gameStarted"
          >
            开始
          </a-button>
          <a-button 
            danger 
            @click="endGame" 
            :disabled="gameEnded"
          >
            结束游戏
          </a-button>
        </div>
        <div class="input-group">
          <a-input 
            v-model:value="userInput" 
            placeholder="请输入内容"
            @pressEnter="sendMessage"
            :disabled="loading"
            size="large"
          />
          <a-button 
            type="primary" 
            @click="sendMessage"
            :loading="loading"
            size="large"
          >
            发送
          </a-button>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, onMounted, nextTick, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { message as antMessage } from 'ant-design-vue';
import axios from 'axios';

const route = useRoute();
const router = useRouter();

const roomId = ref(route.params.roomId);
const currentRoomId = ref(Number(roomId.value) || null);
const messages = ref([]);
const userInput = ref('');
const loading = ref(false);
const gameStarted = ref(false);
const gameEnded = ref(false);
const roomList = ref([]);
const chatAreaRef = ref(null);

// 头像
const aiAvatar = 'https://api.dicebear.com/7.x/bottts/svg?seed=ai';
const userAvatar = 'https://api.dicebear.com/7.x/adventurer/svg?seed=player&background=%23eef2ff';

// 滚动到底部
const scrollToBottom = () => {
  nextTick(() => {
    if (chatAreaRef.value) {
      chatAreaRef.value.scrollTop = chatAreaRef.value.scrollHeight;
    }
  });
};

// 获取房间列表并映射 id
const fetchRoomList = async () => {
  try {
    const response = await axios.get('http://localhost:8080/rooms');
    // 后端返回 roomId 字段，前端使用 id 方便 v-for/key
    roomList.value = (response.data || []).map(r => ({
      id: Number(r.roomId),
      roomId: r.roomId,
      messages: r.messages || []
    }));
  } catch (error) {
    console.error('获取房间列表失败:', error);
  }
};

// 加载指定房间的历史消息
const loadRoomMessages = async (loadRoomId) => {
  try {
    // 确保房间列表是最新的
    await fetchRoomList();
    const room = roomList.value.find(r => Number(r.id) === Number(loadRoomId));
    if (room && Array.isArray(room.messages)) {
      // 过滤 system 消息，统一 role 为 'user' | 'assistant' | 'system'
      messages.value = room.messages
        .filter(m => m.role !== 'system')
        .map(m => ({
          role: m.role === 'assistant' ? 'ai' : 'user',
          content: m.content
        }));
      gameStarted.value = messages.value.some(m => m.role === 'user' && m.content === '开始');
      gameEnded.value = messages.value.some(m => m.content && m.content.includes('游戏结束'));
      scrollToBottom();
    } else {
      messages.value = [];
      gameStarted.value = false;
      gameEnded.value = false;
    }
  } catch (error) {
    console.error('加载房间消息失败:', error);
  }
};

// 切换房间
const switchRoom = (newRoomId) => {
  if (!newRoomId) return;
  router.push(`/chat/${newRoomId}`);
};

// 监听路由变化并加载历史
watch(() => route.params.roomId, (newRoomId) => {
  if (newRoomId) {
    roomId.value = newRoomId;
    currentRoomId.value = Number(newRoomId);
    messages.value = [];
    gameStarted.value = false;
    gameEnded.value = false;
    userInput.value = '';
    loadRoomMessages(currentRoomId.value);
  }
});

// 发送消息到后端（使用 currentRoomId）
const sendMessageToBackend = async (content) => {
  if (!currentRoomId.value) {
    antMessage.error('房间未指定');
    return;
  }
  loading.value = true;
  try {
    const response = await axios.post(
      `http://localhost:8080/${currentRoomId.value}/chat`,
      null,
      {
        params: {
          userPrompt: content
        }
      }
    );
    
    const aiReply = response.data || '';
    
    // 添加 AI 回复
    messages.value.push({
      role: 'ai',
      content: aiReply
    });
    
    // 检查是否游戏结束（后端的结束关键字可能是“游戏结束”或“游戏已结束”）
    if (aiReply.includes('游戏结束') || aiReply.includes('游戏已结束')) {
      gameEnded.value = true;
      antMessage.success('游戏已结束');
    }
    
    scrollToBottom();
    await fetchRoomList(); // 更新房间列表
  } catch (error) {
    console.error('发送消息失败:', error);
    antMessage.error('发送消息失败，请重试');
  } finally {
    loading.value = false;
  }
};

// 开始游戏
const startGame = async () => {
  if (gameStarted.value) return;
  gameStarted.value = true;
  
  // 如果没有 roomId，先生成一个并跳转（前端通常在进入页面时已有 roomId）
  if (!currentRoomId.value) {
    const newId = Math.floor(Math.random() * 1000000);
    router.push(`/chat/${newId}`);
    return;
  }
  
  // 添加用户消息
  messages.value.push({ role: 'user', content: '开始' });
  scrollToBottom();
  await sendMessageToBackend('开始');
};

// 发送消息
const sendMessage = async () => {
  if (!userInput.value.trim() || loading.value) return;
  
  if (!gameStarted.value && userInput.value.trim() === '开始') {
    await startGame();
    userInput.value = '';
    return;
  }
  
  if (!gameStarted.value) {
    antMessage.warning('请先点击开始按钮开始游戏');
    return;
  }
  
  const content = userInput.value.trim();
  userInput.value = '';
  
  // 添加用户消息
  messages.value.push({ role: 'user', content });
  scrollToBottom();
  
  await sendMessageToBackend(content);
};

// 结束游戏
const endGame = async () => {
  if (gameEnded.value) return;
  
  messages.value.push({ role: 'user', content: '结束' });
  scrollToBottom();
  await sendMessageToBackend('结束');
};

onMounted(async () => {
  await fetchRoomList();
  // 如果路由里有 roomId，加载对应历史；否则不自动创建
  if (route.params.roomId) {
    currentRoomId.value = Number(route.params.roomId);
    await loadRoomMessages(currentRoomId.value);
  }
});
</script>

<style scoped>
/* 关键：当父容器变为 grid（如 #app 在 >=1024px）时，确保本组件横跨两列 */
.chat-container {
  display: flex;
  min-height: 100vh;
  background-color: #f0f2f5;
  min-width: 0;
  grid-column: 1 / -1;
}

/* 侧边栏 */
.sidebar {
  flex: 0 0 260px;
  width: 260px;
  min-width: 200px;
  max-width: 320px;
  background-color: #fff;
  border-right: 1px solid #e8e8e8;
  display: flex;
  flex-direction: column;
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.05);
}

.sidebar-collapsed {
  width: 0;
  overflow: hidden;
}

/* 保持 sidebar header / content */
.sidebar-header {
  padding: 1rem;
  border-bottom: 1px solid #e5e7eb;
}
.sidebar-header h3 { font-size: 1.125rem; font-weight: 600; color: #1f2937; margin: 0; }
.sidebar-content { flex: 1; overflow-y: auto; }
.empty-state { padding: 1rem; text-align: center; color: #6b7280; font-size: 0.875rem; }

.room-list { padding: 0.75rem; display: flex; flex-direction: column; gap: 0.5rem; }
.room-item { width: 100%; text-align: left; padding: 0.75rem; background-color: #f9fafb; border: none; border-radius: 0.5rem; cursor: pointer; transition: all 0.2s; font-size: 0.875rem; }
.room-item:hover { background-color: #f3f4f6; }
.room-item.active { background-color: #dbeafe; color: #1d4ed8; }
.room-title { font-weight: 500; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.room-subtitle { font-size: 0.75rem; opacity: 0.75; margin-top: 0.25rem; }

/* 主内容区 */
.main-content {
  flex: 1 1 auto;
  display: flex;
  flex-direction: column;
  min-width: 0;
  width: auto;
  min-height: 0; /* 允许 chat-area 在 flex 容器内收缩 */
}

/* 头部 */
.header {
  background-color: white;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  border-bottom: 1px solid #e5e7eb;
  padding: 1rem 1.5rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}
.header h2 {
  margin: 0 0 0.5rem 0;
  font-size: 1.5rem;
  color: #1f2937;
}
.room-id {
  font-size: 0.875rem;
  color: #6b7280;
  background-color: #f3f4f6;
  padding: 0.5rem 1rem;
  border-radius: 1rem;
}
.header-content { display: flex; align-items: center; justify-content: space-between; gap: 1rem; }
.toggle-button, .back-button { color: #4b5563; background: none; border: none; cursor: pointer; padding: 0.5rem; transition: color 0.2s; }
.toggle-button { margin-right: 0.5rem; font-size: 1.25rem; }
.toggle-button:hover, .back-button:hover { color: #1f2937; }
.chevron-icon { display: inline-block; transition: transform 0.3s; }
.chevron-icon.rotated { transform: rotate(180deg); }
.room-title-header { font-size: 1.25rem; font-weight: 600; color: #1f2937; margin: 0; }

/* 聊天区域：限制最大宽度并居中，避免在中等宽度突变 */
.chat-area {
  flex: 1 1 auto;      /* 关键：让 chat-area 占据剩余空间并可收缩 */
  min-height: 0;       /* 关键：允许在 flex 容器内正确滚动/收缩 */
  padding: 20px 24px;  /* 固定内边距，避免 vw 导致跳变 */
  width: 100%;
  max-width: 1200px;   /* 可根据需要调整（确保不太窄也不太宽） */
  margin: 0 auto;      /* 居中，但不会强制过窄 */
  overflow-y: auto;    /* 聊天内容内部滚动，底部输入始终可见 */
  background: #ffffff;
  box-sizing: border-box;
}
/* 空对话时居中显示提示，视觉更友好 */
.empty-chat {
  display: flex;
  align-items: center;
  justify-content: center;
  color: #9ca3af;
  padding: 2rem;
  min-height: 0;
}

.message-wrapper { display: flex; align-items: flex-start; gap: 0.75rem; animation: fadeIn 0.3s ease-in; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
.user-message { flex-direction: row-reverse; }

.avatar { flex-shrink: 0; width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 1.25rem; }
.avatar-user { background-color: #3b82f6; }
.avatar-ai { background-color: #10b981; }
.avatar-icon { filter: brightness(0) invert(1); }

.message-bubble {
  max-width: 78%;
  padding: 0.75rem 1rem;
  border-radius: 1rem;
  box-shadow: 0 1px 2px rgba(0,0,0,0.05);
  background-color: #1d4ed8;
  color: #fff;
}
.bubble-user { background-color: #3b82f6; color: white; border-top-right-radius: 0; }
.bubble-ai { background-color: white; color: #1f2937; border: 1px solid #e5e7eb; border-top-left-radius: 0; }
.message-text { white-space: pre-wrap; word-break: break-word; margin: 0; line-height: 1.5; }

.loading-dots { display: flex; gap: 0.25rem; }
.dot { width: 0.5rem; height: 0.5rem; background-color: #9ca3af; border-radius: 50%; animation: bounce 1.4s infinite ease-in-out both; }
@keyframes bounce { 0%,80%,100% { transform: scale(0); } 40% { transform: scale(1); } }

/* 输入区域 */
.input-area {
  border-top: 1px solid #e5e7eb;
  background-color: white;
  padding: 12px 16px;
  flex: 0 0 auto; /* 固定在底部，不被 chat-area 覆盖 */
}
.action-buttons { display: flex; gap: 0.75rem; margin-bottom: 0.75rem; }
.action-btn { padding: 0.5rem 1.5rem; border-radius: 0.5rem; font-weight: 500; border: none; cursor: pointer; transition: all 0.2s; }
.start-btn { background-color: #10b981; color: white; box-shadow: 0 1px 2px rgba(0,0,0,0.05); }
.start-btn:hover:not(.disabled) { background-color: #059669; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
.end-btn { background-color: #ef4444; color: white; box-shadow: 0 1px 2px rgba(0,0,0,0.05); }
.end-btn:hover:not(.disabled) { background-color: #dc2626; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
.action-btn.disabled { background-color: #d1d5db; color: #6b7280; cursor: not-allowed; box-shadow: none; }

.input-group { display: flex; gap: 0.75rem; }
.message-input { flex: 1; padding: 0.75rem 1rem; border: 1px solid #d1d5db; border-radius: 0.5rem; font-size: 1rem; transition: all 0.2s; }
.message-input:focus { outline: none; border-color: #3b82f6; box-shadow: 0 0 0 3px rgba(59,130,246,0.1); }
.message-input:disabled { background-color: #f3f4f6; cursor: not-allowed; }

.send-btn { padding: 0.75rem 1.5rem; background-color: #3b82f6; color: white; border: none; border-radius: 0.5rem; font-weight: 500; cursor: pointer; display: flex; align-items: center; gap: 0.5rem; transition: all 0.2s; box-shadow: 0 1px 2px rgba(0,0,0,0.05); }
.send-btn:hover:not(.disabled) { background-color: #2563eb; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
.send-btn.disabled { background-color: #d1d5db; color: #6b7280; cursor: not-allowed; box-shadow: none; }
.send-icon { font-size: 1.125rem; }

/* 响应式调整（避免在 1024px 陷入突变） */
@media (max-width: 1200px) {
  .chat-area { padding: 30px 3.5%; max-width: 1000px; }
}
@media (max-width: 800px) {
  .sidebar { flex: 0 0 100px; width: 100px; min-width: 80px; }
  .chat-area { padding: 12px 8px; max-width: none; margin: 0 8px; }
  .header { padding: 10px; }
}
</style>