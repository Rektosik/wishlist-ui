<script setup lang="ts">
import { onMounted, ref } from "vue";

declare global {
  interface Window {
    __APP_CONFIG__?: {
      apiBase?: string;
    };
  }
}

interface WishItem {
  id: number;
  title: string;
  price: number | null;
}

const apiUrl: string =
  window.__APP_CONFIG__?.apiBase || import.meta.env.VITE_API_URL || "http://localhost:8000";
const newTitle = ref("");
const errorMessage = ref("");
const items = ref<WishItem[]>([]);

async function loadItems(): Promise<void> {
  try {
    const res = await fetch(`${apiUrl}/items`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`); items.value = (await res.json()) as WishItem[]; errorMessage.value = ""; } catch { errorMessage.value = "Не вдалося завантажити список з API"; } }  async function addItem(): Promise<void> { const trimmed = newTitle.value.trim(); if (!trimmed) return; try { const res = await fetch(`${apiUrl}/items`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ title: trimmed }),
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`); items.value.push((await res.json()) as WishItem); newTitle.value = ""; errorMessage.value = ""; } catch { errorMessage.value = "Не вдалося додати елемент"; } }  async function removeItem(id: number): Promise<void> { try { const res = await fetch(`${apiUrl}/items/${id}`, { method: "DELETE" }); if (!res.ok) throw new Error(`HTTP ${res.status}`);
    items.value = items.value.filter((item) => item.id !== id);
    errorMessage.value = "";
  } catch {
    errorMessage.value = "Не вдалося видалити елемент";
  }
}

onMounted(() => {
  void loadItems();
});
</script>

<template>
  <main class="mx-auto max-w-xl p-6">
    <h1 class="mb-4 text-2xl font-bold">
      Wishlist
    </h1>
    <p
      v-if="errorMessage"
      class="mb-3 rounded bg-rose-950 px-3 py-2 text-sm text-rose-300"
    >
      {{ errorMessage }}
    </p>
    <form class="mb-4 flex gap-2" @submit.prevent="addItem">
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
