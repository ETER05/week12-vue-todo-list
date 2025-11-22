<script setup>
import { ref } from 'vue'

const tasks = ref([])
const newTask = ref('')

function addTask() {
  if (newTask.value.trim() != '') {
    tasks.value.push(newTask.value)
    newTask.value = ''
  }
}

function deleteTask(index) {
  tasks.value.splice(index, 1)
}
</script>

<template>
  <div style="display: block; max-width: 100%; margin: 20px; font-family: Arial; text-align: left">
    <h2 style="text-align: center">Daftar Tugas</h2>

    <form @submit.prevent="addTask">
      <input
        v-model="newTask"
        placeholder="Tambahkan Tugas Baru"
        style="padding: 8px; width: 100%; box-sizing: border-box"
      />
      <div style="display: flex; justify-content: flex-end">
        <button type="submit" style="margin-top: 10px; padding: 8px 14px; cursor: pointer">
          Tambah
        </button>
      </div>
    </form>

    <hr />
    <p style="text-align: center; padding-left: 0; margin-left: 0" v-if="tasks.length === 0">
      Tidak Ada Tugas
    </p>
    <ul v-else>
      <li v-for="(task, index) in tasks" :key="index" style="margin-bottom: 8px">
        <button @click="deleteTask(index)" class="delete-btn">Hapus</button>
        {{ task }}
      </li>
    </ul>
  </div>
</template>

<style scoped>
button {
  background-color: greenyellow;
  color: black;
  border: none;
  border-radius: 4px;
}

button:hover {
  background-color: green;
}

ul {
  list-style: none;
  padding-left: 0;
  margin-left: 0;
}

.delete-btn {
  background-color: red;
  color: black;
  border: none;
  padding: 2px 10px;
  border-radius: 2px;
  cursor: pointer;
  transition: 0.2s;
}

.delete-btn:hover {
  background-color: maroon;
}
</style>

<style>
body,
#app {
  display: block !important;
}
</style>
