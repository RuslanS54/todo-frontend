<template>
  <div style="max-width: 900px; margin: 24px auto; font-family: Arial, sans-serif;">
    <h2>To-Do API Tester (Vue + Axios)</h2>

    <section style="padding: 12px; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 16px;">
      <h3>{{ editingId ? 'Редактировать задачу' : 'Создать задачу' }}</h3>

      <div style="display: grid; gap: 8px;">
        <input v-model="form.title" placeholder="Title *" />
        <textarea v-model="form.description" placeholder="Description"></textarea>

        <select v-model="form.status">
          <option value="pending">pending</option>
          <option value="in_progress">in_progress</option>
          <option value="done">done</option>
        </select>

        <div style="display: flex; gap: 8px;">
          <button @click="submit">{{ editingId ? 'Сохранить' : 'Создать' }}</button>
          <button v-if="editingId" @click="resetForm">Отмена</button>
          <button @click="loadTasks">Обновить список</button>
        </div>

        <div v-if="error" style="color: #b00020;">
          <b>Ошибка:</b> {{ error }}
        </div>
      </div>
    </section>

    <section style="padding: 12px; border: 1px solid #ddd; border-radius: 8px;">
      <h3>Список задач</h3>

      <table width="100%" cellpadding="8" cellspacing="0" style="border-collapse: collapse;">
        <thead>
          <tr style="background: #f5f5f5;">
            <th align="left">ID</th>
            <th align="left">Title</th>
            <th align="left">Status</th>
            <th align="left">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="t in tasks" :key="t.id" style="border-top: 1px solid #eee;">
            <td>{{ t.id }}</td>
            <td>
              <div><b>{{ t.title }}</b></div>
              <div style="color: #666; white-space: pre-wrap;">{{ t.description }}</div>
            </td>
            <td>{{ t.status }}</td>
            <td style="display:flex; gap:8px; align-items:center;">
              <button @click="startEdit(t)">Edit</button>
              <button @click="remove(t.id)">Delete</button>
              <button @click="loadOne(t.id)">GET</button>
            </td>
          </tr>

          <tr v-if="tasks.length === 0">
            <td colspan="4" style="padding: 16px; color:#666;">Нет задач</td>
          </tr>
        </tbody>
      </table>

      <div style="margin-top: 12px;">
        <h4>Ответ последнего запроса</h4>
        <pre style="background:#0b1020; color:#e7e7e7; padding:12px; border-radius:8px; overflow:auto;">{{ lastResponse }}</pre>
      </div>
    </section>
  </div>
</template>

<script setup>
import axios from 'axios'
import { onMounted, reactive, ref } from 'vue'

const API_BASE = 'http://127.0.0.1:8000' 
const tasks = ref([])
const error = ref('')
const lastResponse = ref('')
const editingId = ref(null)

const form = reactive({
  title: '',
  description: '',
  status: 'pending',
})

function setLast(data) {
  lastResponse.value = JSON.stringify(data, null, 2)
}

function normalizeError(e) {
  if (e?.response?.data) return JSON.stringify(e.response.data, null, 2)
  return e?.message || 'Unknown error'
}

async function loadTasks() {
  error.value = ''
  try {
    const res = await axios.get(`${API_BASE}/tasks`)
    tasks.value = res.data
    setLast(res.data)
  } catch (e) {
    error.value = normalizeError(e)
  }
}

async function loadOne(id) {
  error.value = ''
  try {
    const res = await axios.get(`${API_BASE}/tasks/${id}`)
    setLast(res.data)
  } catch (e) {
    error.value = normalizeError(e)
  }
}

function resetForm() {
  editingId.value = null
  form.title = ''
  form.description = ''
  form.status = 'pending'
  error.value = ''
}

function startEdit(t) {
  editingId.value = t.id
  form.title = t.title
  form.description = t.description ?? ''
  form.status = t.status
  error.value = ''
}

async function submit() {
  error.value = ''
  try {
    if (!form.title.trim()) {
      error.value = 'title не должен быть пустым'
      return
    }

    if (!editingId.value) {
      const res = await axios.post(`${API_BASE}/tasks`, {
        title: form.title,
        description: form.description,
        status: form.status,
      })
      setLast(res.data)
      resetForm()
      await loadTasks()
    } else {
      const res = await axios.put(`${API_BASE}/tasks/${editingId.value}`, {
        title: form.title,
        description: form.description,
        status: form.status,
      })
      setLast(res.data)
      resetForm()
      await loadTasks()
    }
  } catch (e) {
    error.value = normalizeError(e)
  }
}

async function remove(id) {
  error.value = ''
  try {
    const res = await axios.delete(`${API_BASE}/tasks/${id}`)
    setLast(res.data)
    await loadTasks()
  } catch (e) {
    error.value = normalizeError(e)
  }
}

onMounted(loadTasks)
</script>