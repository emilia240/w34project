<script setup>
import { ref } from 'vue'

// SRP: Todo logic encapsulated in a function
function useTodoList() {
  const todos = ref([])
  const input = ref('')

  function addTodo() {
    if (input.value.trim()) {
      todos.value.push({
        id: Date.now(),
        text: input.value.trim(),
        completed: false,
        timestamp: new Date().toLocaleString() // add timestamp property
      })
      input.value = ''
    }
  }

  function deleteTodo(id) {
    todos.value = todos.value.filter(todo => todo.id !== id)
  }

  function toggleCompleted(id) {
    const todo = todos.value.find(t => t.id === id)
    if (todo) {
      todo.completed = !todo.completed
    }
  }

  return { todos, input, addTodo, deleteTodo, toggleCompleted }
}

const { todos, input, addTodo, deleteTodo, toggleCompleted } = useTodoList()
</script>

<template>
  <div class="max-w-md mx-auto mt-10 p-6 bg-white rounded shadow">
    <h1 class="text-3xl font-bold text-blue-600 mb-4">You did it!</h1>
    <p class="text-red-500 mb-6">
      Visit <a href="https://vuejs.org/" target="_blank" rel="noopener" class="underline text-blue-500">vuejs.org</a> to read the
      documentation
    </p>
    <!-- Todo Input -->
    <div class="flex gap-2 mb-4">
      <input
        v-model="input"
        type="text"
        placeholder="Add a todo..."
        class="flex-1 px-3 py-2 border rounded focus:outline-none focus:ring focus:border-blue-300"
        @keyup.enter="addTodo"
      />
      <button
        @click="addTodo"
        class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Add
      </button>
    </div>
    <!-- Todo List -->
    <ul>
      <li
        v-for="todo in todos"
        :key="todo.id"
        class="py-2 px-3 mb-2 bg-gray-100 rounded flex justify-between items-center"
      >
        <div class="flex items-center">
          <input
            type="checkbox"
            :checked="todo.completed"
            @change="toggleCompleted(todo.id)"
            class="mr-2 accent-yellow-400"
          />
          <span
            :class="todo.completed ? 'line-through text-yellow-500' : ''"
          >
            {{ todo.text }}
          </span>
        </div>
        <div class="flex items-center">
          <span class="text-xs text-gray-500 mr-2">{{ todo.timestamp }}</span>
          <button
            @click="deleteTodo(todo.id)"
            class="px-2 py-1 bg-red-500 text-white rounded hover:bg-red-600"
          >
            Delete
          </button>
        </div>
      </li>
    </ul>
  </div>
</template>

<style scoped>
</style>

<!-- 
checkboxes
another property to todo: completed
add timestamp when created
add a linethrough when completed with checkboxe(yellow) -->


<!-- I want to add a checkbox for each todo item. 
When the checkbox is checked, the todo item should have a yellow line-through style to indicate that it's completed. -->

<!-- For each new to do item added, I want a timestamp to be added to the todo item, indicating when it was created. -->

Smart and dumb components
composables (export and import: destructuring)