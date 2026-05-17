<script setup lang="ts">
import { ref, onMounted, computed } from "vue";

type Todo = {
  id: number;
  title: string;
  details: string;
  completed: boolean;
};

// ===== STATE (React useState → Vue ref) =====
const todos = ref<Todo[]>([]);
const title = ref("");
const details = ref("");
const page = ref(1);
const tasksPerPage = 10;

const searchTerm = ref("");
const filter = ref<"all" | "completed" | "incomplete">("all");

// ===== INIT DATA =====
onMounted(() => {
  document.title = "Todo App";

  const initialTodos: Todo[] = Array.from({ length: 50 }, (_, i) => ({
    id: i + 1,
    title: `Task ${i + 1}`,
    details: `Details for Task ${i + 1}`,
    completed: i % 3 === 0,
  }));

  todos.value = initialTodos;
});

// ===== COMPUTED (React derived state) =====
const filteredTodos = computed(() => {
  return todos.value.filter((todo) => {
    const matchesSearch =
      todo.title.toLowerCase().includes(searchTerm.value.toLowerCase()) ||
      todo.details.toLowerCase().includes(searchTerm.value.toLowerCase());

    const matchesFilter =
      filter.value === "all" ||
      (filter.value === "completed" && todo.completed) ||
      (filter.value === "incomplete" && !todo.completed);

    return matchesSearch && matchesFilter;
  });
});

const totalPages = computed(() =>
  Math.max(1, Math.ceil(filteredTodos.value.length / tasksPerPage))
);

const visibleTodos = computed(() => {
  const start = (page.value - 1) * tasksPerPage;
  return filteredTodos.value.slice(start, start + tasksPerPage);
});

// ===== METHODS =====
const addTask = () => {
  if (!title.value.trim()) return;

  todos.value.unshift({
    id: Date.now(),
    title: title.value,
    details: details.value,
    completed: false,
  });

  title.value = "";
  details.value = "";
};

const toggleCompleted = (id: number) => {
  todos.value = todos.value.map((todo) =>
    todo.id === id ? { ...todo, completed: !todo.completed } : todo
  );
};

const deleteTask = (id: number) => {
  todos.value = todos.value.filter((todo) => todo.id !== id);
};
</script>

<template>
  <div class="max-w-2xl mx-auto mt-10 p-4 bg-white shadow rounded">
    <h1 class="text-2xl font-bold text-center mb-4">Todo List</h1>

    <p class="text-center mb-4">
      Total Tasks: {{ todos.length }}
    </p>

    <!-- ADD TASK -->
    <input v-model="title" placeholder="Task title" class="w-full p-2 border rounded mb-2" />

    <textarea v-model="details" placeholder="Task details" class="w-full p-2 border rounded mb-2" />

    <div class="mb-4 flex gap-2">
      <button @click="addTask" class="px-4 py-2 bg-green-600 text-white rounded">
        Add Task
      </button>

      <button @click="title = ''; details = ''" class="px-4 py-2 bg-gray-500 text-white rounded">
        Clear
      </button>
    </div>

    <!-- FILTER -->
    <div class="flex gap-2 mb-4">
      <button @click="filter = 'all'">All</button>
      <button @click="filter = 'completed'">Completed</button>
      <button @click="filter = 'incomplete'">Incomplete</button>
    </div>

    <!-- LIST -->
    <ul class="space-y-3">
      <li v-for="todo in visibleTodos" :key="todo.id" class="border p-3 rounded">
        <strong>{{ todo.title }}</strong>
        <p>{{ todo.details }}</p>

        <p>{{ todo.completed ? "Completed" : "Incomplete" }}</p>

        <div class="flex gap-2 mt-2">
          <button @click="toggleCompleted(todo.id)" class="bg-yellow-500 text-white px-2">
            Toggle
          </button>

          <button @click="deleteTask(todo.id)" class="bg-red-600 text-white px-2">
            Delete
          </button>
        </div>
      </li>
    </ul>

    <!-- PAGINATION -->
    <div class="flex justify-center gap-4 mt-6">
      <button :disabled="page === 1" @click="page--">Prev</button>

      <span>Page {{ page }} of {{ totalPages }}</span>

      <button :disabled="page === totalPages" @click="page++">Next</button>
    </div>
  </div>
</template>