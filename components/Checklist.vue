<template>
  <div class="relative">
    <div v-if="showModal" class="fixed inset-0 bg-black/30 backdrop-blur-sm z-40" @click="closeModal"></div>
    <div class="p-6 bg-white rounded shadow relative z-10">
      <div class="flex justify-between items-center mb-4">
        <h1 class="text-2xl font-bold">Checklists</h1>
        <div class="flex items-center gap-4">
          <input v-model="search" type="text" placeholder="Search" class="px-4 py-2 border rounded-md w-64"/>
          <button @click="showModal = true" class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded">+ Add</button>
        </div>
      </div>
      <table class="w-full table-auto border-collapse">
        <thead>
          <tr class="bg-gray-100 text-left">
            <th class="px-4 py-2">CHECKLIST NAME</th><th class="px-4 py-2">DESCRIPTION</th>
            <th class="px-4 py-2">ACTIVE</th><th class="px-4 py-2 text-right">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, index) in filteredChecklists" :key="index" class="border-t hover:bg-gray-50">
            <td class="px-4 py-2 font-semibold">{{ item.name }}</td>
            <td class="px-4 py-2">{{ item.description }}</td>
            <td class="px-4 py-2">{{ item.active ? 'Yes' : 'No' }}</td>
            <td class="px-4 py-2 text-right relative">
              <button @click="toggleMenu(index)" class="text-gray-600 hover:text-gray-800">⋯</button>
              <div v-if="activeMenu === index" class="absolute right-0 mt-2 w-32 bg-white shadow-lg rounded-md z-10">
                <button class="block w-full text-left px-4 py-2 hover:bg-gray-100" @click="editItem(index)">Edit</button>
              </div>
            </td>
          </tr>
        </tbody>
      </table>
      <div class="mt-6">
        <button class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-2 rounded">Back</button>
      </div>
    </div>

    <div v-if="showModal" class="fixed top-0 right-0 h-full w-full sm:w-[500px] bg-white p-6 overflow-auto z-50 transition-transform">
      <div class="flex justify-between items-center mb-4">
        <h2 class="text-xl font-semibold">Add item</h2>
        <button @click="closeModal" class="text-gray-600 text-xl">×</button>
      </div>
      <form @submit.prevent="submitForm">
        <div class="mb-4">
          <label class="block font-medium">Checklist Name</label>
          <input v-model="form.name" class="w-full border px-3 py-2 rounded" required />
        </div>
        <div class="mb-4">
          <label class="block font-medium">Description</label>
          <input v-model="form.description" class="w-full border px-3 py-2 rounded" />
        </div>
        <div class="mb-4 flex items-center gap-2">
          <label class="font-medium">Active</label>
          <input type="checkbox" v-model="form.active" />
        </div>

        <h3 class="text-lg font-semibold mt-6 mb-2">Checklist Items</h3>
        <p class="text-sm text-gray-500 mb-2">Minimum one item required*</p>

        <div v-for="(item, index) in form.items" :key="index" class="mb-4 border p-3 rounded">
          <label class="block text-sm font-medium">Title</label>
          <input v-model="item.title" class="w-full border px-3 py-2 rounded mb-2" required />
          <label class="block text-sm font-medium">Data Type</label>
          <select v-model="item.dataType" class="w-full border px-3 py-2 rounded" required>
            <option disabled value="">Choose something</option>
            <option>Text</option>
            <option>Number</option>
            <option>Date</option>
            <option>Checkbox</option>
          </select>
        </div>
        <button type="button" @click="addItem" class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-1 rounded mb-4">Add</button>
        <div class="flex justify-end gap-2">
          <button type="button" @click="closeModal" class="px-4 py-2 border rounded hover:bg-gray-100">Cancel</button>
          <button type="submit" class="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded">Submit</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
const showModal = ref(false)
const search = ref('')
const activeMenu = ref(null)

const form = ref({
  name: '', description: '', active: false,
  items: [ { title: '', dataType: '' }, { title: '', dataType: '' } ]
})

const checklists = ref([
  { name: 'Audit Checklist', description: 'Audit the kitchen equipment and storage and units', active: true },
  { name: 'Cleaning', description: 'Cleanliness Checklist', active: false },
  { name: 'Safety', description: 'Standard Safety checks', active: true },
  { name: 'Hot Work', description: 'Hot work permits', active: false },
  { name: 'Daily Checklist', description: 'Daily checklists', active: true },
  { name: 'Test Checklist', description: 'General Checklist', active: false },
  { name: 'Test Checklist2', description: 'Test Checklist', active: false },
])

const filteredChecklists = computed(() =>
  checklists.value.filter(item => item.name.toLowerCase().includes(search.value.toLowerCase()))
)

function toggleMenu(i) {
  activeMenu.value = activeMenu.value === i ? null : i
}

function editItem(i) {
  alert(`Edit: ${checklists.value[i].name}`)
  activeMenu.value = null
}

function addItem() {
  form.value.items.push({ title: '', dataType: '' })
}

function closeModal() {
  showModal.value = false
}

function submitForm() {
  console.log('Form submitted', form.value)
  closeModal()
}
</script>
