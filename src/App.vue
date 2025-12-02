<template>
  <div class="wrap">
    <h1>计数器</h1>
    <div class="count">{{ count }}</div>
    <div class="row">
      <button class="btn" @click="inc">增加</button>
      <button class="btn ghost" @click="reset">重置</button>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'

const count = ref(0)

onMounted(() => {
  try {
    const saved = localStorage.getItem('vue-counter')
    if (saved !== null) count.value = parseInt(saved, 10) || 0
  } catch {}
})

const inc = () => {
  count.value += 1
  try {
    localStorage.setItem('vue-counter', String(count.value))
  } catch {}
}

const reset = () => {
  count.value = 0
  try {
    localStorage.setItem('vue-counter', '0')
  } catch {}
}
</script>

<style>
:root { --bg: #0f172a; --fg: #e2e8f0; --muted: #94a3b8; --accent: #22d3ee; --card: #111827; --border: #1f2937; }
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, Segoe UI, Helvetica, Arial, sans-serif; background: var(--bg); color: var(--fg); }
.wrap { min-height: 100vh; display: grid; place-items: center; }
.count { font-size: 56px; text-align: center; margin: 12px 0 20px; }
.row { display: flex; gap: 12px; justify-content: center; }
.btn { padding: 12px 18px; border-radius: 10px; border: 1px solid var(--border); background: var(--accent); color: #06141f; font-weight: 600; cursor: pointer; }
.btn.ghost { background: #0b1220; color: var(--fg); }
h1 { text-align: center; margin: 0; }
</style>
