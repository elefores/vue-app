<template>
  <div class="todo-container">
    <h1>📝 My To-Do List</h1>

    <ul class="todo-list">
      <li
        v-for="todo in todos"
        :key="todo.id"
        :class="{ 'todo-item': true, 'completed': todo.completed }"
      >
        <input
          type="checkbox"
          v-model="todo.completed"
        >
        <span>{{ todo.text }}</span>
      </li>
    </ul>

    <div class="stats">
      <div class="stat-item">
        <span class="stat-number">{{ totalTodos }}</span>
        <div class="stat-label">Total Tasks</div>
      </div>
      <div class="stat-item">
        <span class="stat-number">{{ completedTodos }}</span>
        <div class="stat-label">Completed</div>
      </div>
      <div class="stat-item">
        <span class="stat-number">{{ remainingTodos }}</span>
        <div class="stat-label">Remaining</div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ToDoList',
  data() {
    return {
      todos: [
        { id: 1, text: 'Learn Vue 2 basics', completed: true },
        { id: 2, text: 'Build a to-do list app', completed: true },
        { id: 3, text: 'Master Vue components', completed: false },
        { id: 4, text: 'Explore Vue Router', completed: false },
        { id: 5, text: 'Study Vuex for state management', completed: false },
        { id: 6, text: 'Create a full-stack Vue app', completed: false }
      ]
    };
  },
  computed: {
    totalTodos() {
      return this.todos.length;
    },
    completedTodos() {
      return this.todos.filter(todo => todo.completed).length;
    },
    remainingTodos() {
      return this.todos.filter(todo => !todo.completed).length;
    }
  }
};
</script>

<style scoped>
.todo-container {
  background: white;
  border-radius: 10px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  max-width: 600px;
  width: 100%;
  padding: 30px;
}

h1 {
  color: #333;
  margin-bottom: 30px;
  text-align: center;
  font-size: 2em;
}

.todo-list {
  list-style: none;
}

.todo-item {
  background: #f8f9fa;
  margin-bottom: 10px;
  padding: 15px 20px;
  border-radius: 5px;
  display: flex;
  align-items: center;
  transition: all 0.3s ease;
}

.todo-item:hover {
  transform: translateX(5px);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.todo-item.completed {
  background: #e8f5e9;
  opacity: 0.7;
}

.todo-item input[type="checkbox"] {
  margin-right: 15px;
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.todo-item span {
  flex: 1;
  font-size: 1.1em;
  color: #333;
}

.todo-item.completed span {
  text-decoration: line-through;
  color: #888;
}

.stats {
  margin-top: 30px;
  padding-top: 20px;
  border-top: 2px solid #eee;
  display: flex;
  justify-content: space-around;
  text-align: center;
}

.stat-item {
  flex: 1;
}

.stat-number {
  font-size: 2em;
  font-weight: bold;
  color: #667eea;
  display: block;
}

.stat-label {
  color: #888;
  margin-top: 5px;
  font-size: 0.9em;
}
</style>
