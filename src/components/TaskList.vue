<script setup lang="ts">
import { ref, computed, watch } from "vue";

type Task = {
  id: number;
  title: string;
  details: string;
  completed: boolean;
};

const props = defineProps<{
  tasks: Task[];
  searchTerm?: string;
  filter?: "all" | "completed" | "incomplete";
}>();

const emit = defineEmits<{
  (e: "delete-task", id: number): void;
  (e: "edit-task", id: number, updatedTask: Partial<Task>): void;
}>();

const editingId = ref<number | null>(null);
const editTitle = ref("");
const editDetails = ref("");
const editCompleted = ref(false);

const currentPage = ref(1);
const tasksPerPage = 10;

watch(
  () => [props.tasks, props.searchTerm, props.filter],
  () => {
    currentPage.value = 1;
  }
);

const filteredTasks = computed(() => {
  return props.tasks.filter((task) => {
    const matchesSearch =
      task.title
        .toLowerCase()
        .includes((props.searchTerm || "").toLowerCase()) ||
      task.details
        .toLowerCase()
        .includes((props.searchTerm || "").toLowerCase());

    const matchesFilter =
      props.filter === "all" ||
      !props.filter ||
      (props.filter === "completed" && task.completed) ||
      (props.filter === "incomplete" && !task.completed);

    return matchesSearch && matchesFilter;
  });
});

const indexOfLastTask = computed(
  () => currentPage.value * tasksPerPage
);

const indexOfFirstTask = computed(
  () => indexOfLastTask.value - tasksPerPage
);

const currentTasks = computed(() =>
  filteredTasks.value.slice(
    indexOfFirstTask.value,
    indexOfLastTask.value
  )
);

const totalPages = computed(() =>
  Math.max(1, Math.ceil(filteredTasks.value.length / tasksPerPage))
);

const startEdit = (task: Task) => {
  editingId.value = task.id;
  editTitle.value = task.title;
  editDetails.value = task.details;
  editCompleted.value = task.completed;
};

const saveEdit = (id: number) => {
  emit("edit-task", id, {
    title: editTitle.value,
    details: editDetails.value,
    completed: editCompleted.value,
  });

  editingId.value = null;
};
</script>

<template>
  <div class="space-y-4">
    <p
      v-if="currentTasks.length === 0"
      class="text-center text-gray-600"
    >
      No tasks found.
    </p>

    <div
      v-for="task in currentTasks"
      :key="task.id"
      class="bg-gray-50 p-4 rounded-lg shadow hover:shadow-md transition-shadow"
    >
      <div v-if="editingId === task.id" class="space-y-2">
        <input
          v-model="editTitle"
          placeholder="Task title"
          class="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <textarea
          v-model="editDetails"
          placeholder="Task details"
          class="w-full p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
        />

        <select
          v-model="editCompleted"
          class="p-2 border rounded"
        >
          <option :value="false">Incomplete</option>
          <option :value="true">Completed</option>
        </select>

        <div class="flex gap-2">
          <button
            @click="saveEdit(task.id)"
            class="px-3 py-1 bg-green-600 text-white rounded hover:bg-green-700"
          >
            Save
          </button>

          <button
            @click="editingId = null"
            class="px-3 py-1 bg-gray-300 rounded hover:bg-gray-400"
          >
            Cancel
          </button>
        </div>
      </div>

      <div
        v-else
        class="flex flex-col sm:flex-row sm:justify-between sm:items-center"
      >
        <div>
          <h3 class="font-semibold text-lg">
            {{ task.title }}
          </h3>

          <p class="text-gray-600">
            {{ task.details }}
          </p>

          <span
            class="inline-block mt-1 px-2 py-1 rounded-full text-sm font-medium"
            :class="
              task.completed
                ? 'bg-green-100 text-green-800'
                : 'bg-yellow-100 text-yellow-800'
            "
          >
            {{ task.completed ? "Completed" : "Incomplete" }}
          </span>
        </div>

        <div class="flex gap-2 mt-2 sm:mt-0">
          <button
            @click="startEdit(task)"
            class="px-3 py-1 bg-blue-600 text-white rounded hover:bg-blue-700"
          >
            Edit
          </button>

          <button
            @click="emit('delete-task', task.id)"
            class="px-3 py-1 bg-red-600 text-white rounded hover:bg-red-700"
          >
            Delete
          </button>
        </div>
      </div>
    </div>

    <div class="flex justify-center items-center gap-4 mt-6">
      <button
        :disabled="currentPage === 1"
        @click="currentPage--"
        class="px-4 py-2 bg-gray-200 rounded disabled:opacity-50 hover:bg-gray-300"
      >
        Prev
      </button>

      <span class="font-medium">
        Page {{ currentPage }} of {{ totalPages }}
      </span>

      <button
        :disabled="currentPage === totalPages"
        @click="currentPage++"
        class="px-4 py-2 bg-gray-200 rounded disabled:opacity-50 hover:bg-gray-300"
      >
        Next
      </button>
    </div>
  </div>
</template>