<script setup lang="ts">
import { onMounted, ref } from "vue";

interface WishItem {
  id: number;
  title: string;
  price?: number | null;
}

const apiUrl = (import.meta.env.VITE_API_URL as string | undefined) || "http://localhost:8000";
const newTitle = ref("");
const errorMessage = ref("");
const items = ref<WishItem[]>([]);

async function loadItems(): Promise<void> {
  errorMessage.value = "";
  try {
    const res = await fetch(`${apiUrl}/items`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    items.value = (await res.json()) as WishItem[];
  } catch {
    errorMessage.value = "Не вдалося завантажити список з API";
  }
}

async function addItem(): Promise<void> {
  const trimmed = newTitle.value.trim();
  if (!trimmed) return;
  errorMessage.value = "";
  try {
    const res = await fetch(`${apiUrl}/items`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title: trimmed }),
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const created = (await res.json()) as WishItem;
    items.value.push(created);
    newTitle.value = "";
  } catch {
    errorMessage.value = "Помилка при додаванні елемента";
  }
}

function removeLocalItem(id: number): void {
  items.value = items.value.filter((item) => item.id !== id);
}

onMounted(() => {
  void loadItems();
});
</script>

<template>
  <main class="mx-auto max-w-xl p-6">
    <h1 class="mb-4 text-2xl font-bold">Wishlist</h1>
    <p v-if="errorMessage" class="mb-3 rounded bg-rose-950 px-3 py-2 text-sm text-rose-300">
      {{ errorMessage }}
    </p>
    <form class="mb-4 flex gap-2" @submit.prevent="addItem">
      <input
        v-model="newTitle"
        type="text"
        placeholder="Нове бажання..."
        class="flex-1 rounded border border-slate-700 bg-slate-900 px-3 py-2 text-sm"
      />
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
          @click="removeLocalItem(item.id)"
        >
          Приховати
        </button>
      </li>
    </ul>
  </main>
</template>
