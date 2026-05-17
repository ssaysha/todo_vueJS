<script setup lang="ts">
import { ref, computed } from "vue";
import TaskList from "./components/TaskList.vue";

type Task = {
  id: number;
  title: string;
  details: string;
  completed: boolean;
};

type FilterType = "all" | "completed" | "incomplete";

// ===== STATE =====
const tasks = ref<Task[]>(
  Array.from({ length: 50 }, (_, i) => ({
    id: i + 1,
    title: `Task ${i + 1}`,
    details: `Details for Task ${i + 1}`,
    completed: i % 3 === 0,
  }))
);

const newTitle = ref("");
const newDetails = ref("");
const searchTerm = ref("");
const filter = ref<FilterType>("all");

// ===== ADD TASK =====
const addTask = () => {
  if (!newTitle.value.trim()) return;

  const newTask: Task = {
    id: Date.now(),
    title: newTitle.value,
    details: newDetails.value,
    completed: false,
  };

  tasks.value.unshift(newTask);

  newTitle.value = "";
  newDetails.value = "";
};

// ===== DELETE TASK =====
const deleteTask = (id: number) => {
  if (window.confirm("Are you sure you want to delete this task?")) {
    tasks.value = tasks.value.filter((task) => task.id !== id);
  }
};

// ===== EDIT TASK =====
const editTask = (id: number, updatedTask: Partial<Task>) => {
  tasks.value = tasks.value.map((task) =>
    task.id === id ? { ...task, ...updatedTask } : task
  );
};

// ===== FILTERED TASK COUNT =====
const filteredTasksCount = computed(() => {
  return tasks.value.filter((task) => {
    const matchesSearch =
      task.title.toLowerCase().includes(searchTerm.value.toLowerCase()) ||
      task.details.toLowerCase().includes(searchTerm.value.toLowerCase());

    const matchesFilter =
      filter.value === "all" ||
      (filter.value === "completed" && task.completed) ||
      (filter.value === "incomplete" && !task.completed);

    return matchesSearch && matchesFilter;
  }).length;
});
</script>

<template>
  <div class="max-w-3xl mx-auto mt-10 p-6 bg-white shadow rounded">
    <h1 class="text-3xl font-bold mb-6 text-center">
      Aisha's Todo List
    </h1>

    <!-- ADD TASK -->
    <div class="mb-6 space-y-3">
      <input
        v-model="newTitle"
        type="text"
        placeholder="Task title"
        class="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
      />

      <textarea
        v-model="newDetails"
        placeholder="Task details"
        class="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
      />

      <button
        @click="addTask"
        class="w-full bg-green-600 text-white p-2 rounded hover:bg-green-700"
      >
        Add Task
      </button>
    </div>

    <!-- SEARCH & FILTER -->
    <div class="mb-4 flex flex-col sm:flex-row sm:items-center gap-2">
      <div class="flex-1 flex gap-2 items-center">
        <input
          v-model="searchTerm"
          type="text"
          placeholder="Search tasks..."
          class="flex-1 p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <button
          v-if="searchTerm"
          @click="searchTerm = ''"
          class="px-2 py-1 bg-gray-300 rounded hover:bg-gray-400"
        >
          Clear
        </button>
      </div>

      <div class="flex gap-2 flex-wrap mt-2 sm:mt-0">
        <button
          @click="filter = 'all'"
          :class="[
            'px-3 py-2 rounded',
            filter === 'all'
              ? 'bg-blue-600 text-white'
              : 'bg-gray-200'
          ]"
        >
          All
        </button>

        <button
          @click="filter = 'completed'"
          :class="[
            'px-3 py-2 rounded',
            filter === 'completed'
              ? 'bg-blue-600 text-white'
              : 'bg-gray-200'
          ]"
        >
          Completed
        </button>

        <button
          @click="filter = 'incomplete'"
          :class="[
            'px-3 py-2 rounded',
            filter === 'incomplete'
              ? 'bg-blue-600 text-white'
              : 'bg-gray-200'
          ]"
        >
          Incomplete
        </button>
      </div>
    </div>

    <!-- TOTAL -->
    <p class="mb-2 text-gray-700 font-medium">
      Total Tasks Found: {{ filteredTasksCount }}
    </p>

    <!-- TASK LIST -->
    <TaskList
      :tasks="tasks"
      :onDelete="deleteTask"
      :onEdit="editTask"
      :searchTerm="searchTerm"
      :filter="filter"
    />
  </div>
</template>