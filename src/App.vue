<script setup lang="ts">
import { ref } from "vue";

interface WishItem {
  id: number;
  title: string;
}

const newTitle = ref("");
const items = ref<WishItem[]>([
  { id: 1, title: "Ультраширокий монітор" },
  { id: 2, title: "Книга про розподілені системи" },
]);

function addItem(): void {
  const trimmed = newTitle.value.trim();
  if (!trimmed) return;
  items.value.push({
    id: Date.now(),
    title: trimmed,
  });
  newTitle.value = "";
}

function removeItem(id: number): void {
  items.value = items.value.filter((item) => item.id !== id);
}
</script>

<template>
  <main class="mx-auto max-w-xl p-6">
    <h1 class="mb-4 text-2xl font-bold">
      Wishlist
    </h1>
    <form
      class="mb-4 flex gap-2"
      @submit.prevent="addItem"
    >
      <input
        v-model="newTitle"
        type="text"
        placeholder="Нове бажання..."
        class="flex-1 rounded border border-slate-700 bg-slate-900 px-3 py-2 text-sm"
      >
      <button
        type="submit"
        class="rounded bg-indigo-600 px-4 py-2 text-sm font-medium hover:bg-indigo-500"
      >
        Додати
      </button>
    </form>
    <ul class="space-y-2">
      <li
        v-for="item in items"
        :key="item.id"
        class="flex items-center justify-between rounded border border-slate-800 bg-slate-900 px-3 py-2"
      >
        <span>{{ item.title }}</span>
        <button
          type="button"
          class="text-xs text-rose-400 hover:text-rose-300"
          @click="removeItem(item.id)"
        >
          Видалити
        </button>
      </li>
    </ul>
  </main>
</template>
