<template>
  <div class="app-container">
    <h1>待办事项</h1>
    
    <!-- 统计栏 -->
    <div class="stats">
      <div class="stat-item">
        <div class="stat-number">{{ todos.length }}</div>
        <div class="stat-label">总数</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">{{ completedCount }}</div>
        <div class="stat-label">已完成</div>
      </div>
      <div class="stat-item">
        <div class="stat-number">{{ pendingCount }}</div>
        <div class="stat-label">待完成</div>
      </div>
    </div>
    
    <!-- 排序选择 -->
    <div class="sort-container">
      <select v-model="sortBy" @change="sortTodos">
        <option value="priority">按优先级</option>
        <option value="completed">按完成状态</option>
      </select>
    </div>
    
    <!-- 添加待办事项 -->
    <div class="add-todo">
      <input 
        v-model="newTodoText" 
        placeholder="输入待办事项..." 
        @keyup.enter="addTodo"
      />
      <select v-model="newTodoPriority">
        <option value="low">低</option>
        <option value="medium">中</option>
        <option value="high">高</option>
      </select>
      <button @click="addTodo">添加</button>
    </div>
    
    <!-- 待办事项列表 -->
    <ul class="todo-list">
      <li 
        v-for="todo in sortedTodos" 
        :key="todo.id" 
        class="todo-item" 
        :class="{ 
          completed: todo.completed, 
          [todo.priority]: true 
        }"
      >
        <input 
          type="checkbox" 
          v-model="todo.completed" 
          @change="saveTodos"
        />
        <div class="todo-content">{{ todo.text }}</div>
        <div class="todo-priority" :class="todo.priority">
          {{ getPriorityText(todo.priority) }}
        </div>
        <button @click="deleteTodo(todo.id)">删除</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      todos: [],
      newTodoText: '',
      newTodoPriority: 'low',
      sortBy: 'priority'
    }
  },
  computed: {
    completedCount() {
      return this.todos.filter(todo => todo.completed).length
    },
    pendingCount() {
      return this.todos.filter(todo => !todo.completed).length
    },
    sortedTodos() {
      return this.todos.slice().sort((a, b) => {
        if (this.sortBy === 'priority') {
          const priorityOrder = { high: 0, medium: 1, low: 2 }
          return priorityOrder[a.priority] - priorityOrder[b.priority]
        } else if (this.sortBy === 'completed') {
          if (a.completed && !b.completed) return 1
          if (!a.completed && b.completed) return -1
        }
        return 0
      })
    }
  },
  mounted() {
    this.loadTodos()
  },
  methods: {
    loadTodos() {
      const savedTodos = localStorage.getItem('todos')
      if (savedTodos) {
        this.todos = JSON.parse(savedTodos)
      }
    },
    saveTodos() {
      localStorage.setItem('todos', JSON.stringify(this.todos))
    },
    addTodo() {
      if (this.newTodoText.trim()) {
        const newTodo = {
          id: Date.now(),
          text: this.newTodoText.trim(),
          priority: this.newTodoPriority,
          completed: false
        }
        this.todos.push(newTodo)
        this.newTodoText = ''
        this.newTodoPriority = 'low'
        this.saveTodos()
      }
    },
    deleteTodo(id) {
      this.todos = this.todos.filter(todo => todo.id !== id)
      this.saveTodos()
    },
    sortTodos() {
      // 排序逻辑在computed中处理
    },
    getPriorityText(priority) {
      const priorityMap = { high: '高', medium: '中', low: '低' }
      return priorityMap[priority]
    }
  }
}
</script>