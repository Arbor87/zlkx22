<template>
  <div class="container">
    <h1>ToDoList</h1>
    <!-- 任务添加 -->
    <div class="add-task">
      <input type="text" v-model="taskContent" placeholder="请输入新的项目..." @keyup.enter="addTask">
      <button class="btn btn-add" @click="addTask">添加</button>
    </div>
    <!-- 任务列表 -->
    <ul class="task-list">
      <li v-if="tasks.length === 0" class="empty-tip">暂无任务，请添加一个吧~</li>
      <li v-for="(task, index) in tasks" :key="index" class="task-item" :class="{ completed: task.completed }">
        <input type="checkbox" class="task-checkbox" v-model="task.completed" @change="saveTasks">
        <span class="task-text">{{ task.content }}</span>
        <button class="delete-btn" @click="deleteTask(index)">×</button>
      </li>
    </ul>
    <!-- 清空界面 -->
    <button class="btn btn-clear" @click="clearAllTasks">全部清除</button>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';

interface Task {
  content: string;
  completed: boolean;
}

const taskContent = ref('');
const tasks = ref<Task[]>([]);

// 初始化任务列表
onMounted(() => {
  const savedTasks = localStorage.getItem('todoTasks');
  if (savedTasks) {
    tasks.value = JSON.parse(savedTasks);
  }
});

// 保存任务到本地存储
const saveTasks = () => {
  localStorage.setItem('todoTasks', JSON.stringify(tasks.value));
};

// 添加新任务
const addTask = () => {
  if (!taskContent.value.trim()) {
    alert('请输入任务内容！');
    return;
  }
  
  tasks.value.unshift({
    content: taskContent.value.trim(),
    completed: false
  });
  
  taskContent.value = '';
  saveTasks();
};

// 删除单个任务
const deleteTask = (index: number) => {
  if (confirm('确定要删除这个任务吗？')) {
    tasks.value.splice(index, 1);
    saveTasks();
  }
};

// 清空所有任务
const clearAllTasks = () => {
  if (tasks.value.length === 0) {
    alert('当前没有任务可以清空！');
    return;
  }
  
  if (confirm('确定要清空所有任务吗？此操作不可恢复！')) {
    tasks.value = [];
    saveTasks();
  }
};
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background-color: rgb(243, 243, 244);
  padding: 50px;
}

.container {
  background-color: white;
  border-radius: 10px;
  margin: 0 auto;
  padding: 30px;
  max-width: 800px;
}

h1 {
  text-align: center;
  margin-bottom: 10px;
}

.add-task {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.testinput {
  border-radius: 10px;
}

input[type="text"] {
  flex: 1;
  border-radius: 10px;
  border: 2px solid rgb(172, 172, 172);
  font-size: 16px;
  padding: 14px 16px;
  outline: none;
}

.btn {
  border-radius: 5px;
  padding: 12px 20px;
  outline: none;
  cursor: pointer;
  font-size: 16px;
  border: none;
}

.btn-add {
  background-color: #42b983;
  color: white;
}

.btn-add:hover {
  background-color: #359e6f;
}

.btn-clear {
  background-color: #ff4d4f;
  width: 100%;
  margin: 10px 0;
  color: white;
}

.btn-clear:hover {
  background-color: #f86264;
}

.task-list {
  list-style: none;
  gap: 10px;
  display: flex;
  flex-direction: column;
  padding: 0;
  margin: 0;
}

.empty-tip {
  text-align: center;
  color: rgb(172, 172, 172);
  margin: 20px 20px 30px 20px;
  font-size: 16px;
}

.task-item {
  display: flex;
  align-items: center;
  padding: 12px 15px;
  background-color: #fafafa;
  border-radius: 5px;
  justify-content: space-between;
  border-left: 3px solid #42b983;
}

.task-item.completed {
  border-left-color: #999;
  opacity: 0.7;
}

.task-item.completed .task-text {
  text-decoration: line-through;
  color: #999;
}

.task-text {
  flex: 1;
  margin: 0 15px;
  font-size: 16px;
}

.delete-btn {
  background-color: transparent;
  color: #ff4d4f;
  border: none;
  cursor: pointer;
  font-size: 18px;
}

.delete-btn:hover {
  color: #d9363e;
}
</style>