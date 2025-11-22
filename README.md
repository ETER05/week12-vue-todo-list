# Assignment: Vue.js – Simple To-Do List

## Identitas

- Nama : Wicaksono Hadidul Mannan
- NIM : F1D02310095

---

## Deskripsi Tugas

Pada tugas ini saya membuat aplikasi To-Do List sederhana menggunakan Vue.js.
Aplikasi memiliki fitur:

- Menambah tugas
- Menghapus tugas
- Menampilkan pesan saat daftar kosong
- Menggunakan reaktifitas dengan `ref()`

---

## Setup Project

```sh
npm install
```

Jalankan Kode untuk Development

```sh
npm run dev
```

Jalankan Kode untuk Production

```sh
npm run build
```

---

## Hasil

1. Tampilan Awal

   ![screenshot](/screenshot/tampilantidakadatugas.png)

2. addTask()

   ![screenshot](</screenshot/addTask().png>)

3. Hasil addTask()

   ![screenshot](</screenshot/hasiladdTask().png>)

4. deleteTask(index)

   ![screenshot](</screenshot/deleteTask(index).png>)

5. Hasil deleteTask(index)

   ![screenshot](</screenshot/hasildeleteTask(index).png>)

### Penjelasan

1. Cara Kerja addTask()

   ```vue
   // fungsi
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
   </script>

   // form
   <template>
     <form @submit.prevent="addTask">
       <input
         v-model="newTask"
         placeholder="Tambahkan Tugas Baru"
         style="padding: 8px; width: 100%; box-sizing: border-box"
       />
       <div style="display: flex; justify-content: flex-end">
         <button type="submit">Tambah</button>
       </div>
     </form>
   </template>
   ```

   Pada web akan ditampilkan sebuah form, ketika mengisi form maka akan digunakan variabel `newTask` kemudian submit akan menjalankan fungsi `addTask()` yang akan menambakan data pada variabel `newTask` ke array `tasks`, namun data yang ditambah otomatis akan hilang ketika web di refresh sehingga dibutuhkan `form @submit.prevent`.

   Penjelasan addTask() lebih lanjut -> newTask akan dicek apakah kosong atau tidak (trim akan menghapus spasi kosong di awal dan akhir string), bila kosong maka akan diabaikan dan ketika tidak kosong maka akan ditambahkan ke array `tasks` dengan `push` yang selanjutnya variabel `newTask` dikosongkan.

2. Cara Kerja 'v-for' -> Menampilkan Data

   ```vue
   <template>
       <p style="text-align: center; padding-left: 0; margin-left: 0" v-if="tasks.length === 0">
       Tidak Ada Tugas
       </p>
       <ul v-else>
       <li v-for="(task, index) in tasks" :key="index" style="margin-bottom: 8px">
           <button @click="deleteTask(index)" class="delete-btn">Hapus</button>
           {{ task }}
       </li>
   </template>
   ```

   Untuk menampilkan data akan digunakan `v-if` dan `v-else` yaitu ketika array `tasks` kosong maka akan ditampilkan tulisan "Tidak Ada Tugas". Namun, ketika array `tasks` memiliki isi maka akan dilakukan perulangan untuk menampilkan data pada array dengan menggunakan `v-for`.

3. Cara Kerja deleteTask(index)

   ```vue
   // fungsi
   <script setup>
   import { ref } from 'vue'

   const tasks = ref([])
   const newTask = ref('')

   function deleteTask(index) {
     tasks.value.splice(index, 1)
   }
   </script>

   // tombol
   <template>
     <li v-for="(task, index) in tasks" :key="index" style="margin-bottom: 8px">
       <button @click="deleteTask(index)" class="delete-btn">Hapus</button>
       {{ task }}
     </li>
   </template>
   ```

   Untuk menghapus data, diperlukan adanya `index` sehingga data yang dihapus adalah data yang tidak diinginkan. Dalam hal ini akan digunakan list yang menampilkan data dan akan menggunakan `index` pada list tersebut, untuk menghapus akan digunakan sebuah tombol untuk menjalankan fungsi `deleteTask(index)`.

   Penjelasan deleteTask(index) lebih lanjut -> `splice` berfungsi untuk menghapus atau menambah data pada array `splice` memiliki paramater `array.splice(start, deleteCount, item1, item2, ...)`. Parameter start adalah posisi index dimana penghapusan atau penambahan dimulai, deleteCount adalah jumlah data yang akan dihapus mulai dari index start, item1-seterusnya adalah data yang akan ditambahkan.
