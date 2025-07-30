<template>
  <div class="p-6">
    <h1 class="text-2xl font-bold mb-4">Specification Groups</h1>


    <div class="flex justify-between items-center mb-4">
      <div class="flex gap-2">
        <input v-model="search" type="text" placeholder="Search" class="border rounded px-4 py-2 bg-gray-100" />
        <button class="border px-4 py-2 rounded bg-gray-100">Filter by ⌄</button>
      </div>
      <button @click="openModal()" class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded">
        + Add
      </button>
    </div>


    <table class="min-w-full border border-gray-200">
      <thead class="bg-gray-100">
        <tr>
          <th class="px-4 py-2 text-left">NAME</th>
          <th class="px-4 py-2 text-left">VESSEL</th>
          <th class="px-4 py-2 text-left">GROUP NO</th>
          <th class="px-4 py-2 text-right">Actions</th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="(item, index) in filteredData"
          :key="index"
          class="border-b"
        >
          <td class="px-4 py-2">{{ item.name }}</td>
          <td class="px-4 py-2">{{ item.vessel }}</td>
          <td class="px-4 py-2">{{ item.groupNo }}</td>
          <td class="px-4 py-2 text-right">
            <div class="relative inline-block text-left">
              <button @click="toggleDropdown(index)">...</button>
              <div
                v-if="activeDropdown === index"
                class="absolute right-0 mt-2 w-28 bg-white border rounded shadow z-10"
              >
                <button @click="editSpec(index)" class="block w-full text-left px-4 py-2 hover:bg-gray-100">
                  Edit
                </button>
                <button @click="deleteSpec(index)" class="block w-full text-left px-4 py-2 hover:bg-gray-100 text-red-600">
                  Delete
                </button>
              </div>
            </div>
          </td>
        </tr>
      </tbody>
    </table>

 
    <div v-if="showModal" class="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center z-50">
      <div class="bg-white p-6 rounded shadow-lg w-full max-w-md relative">
        <button @click="closeModal" class="absolute top-2 right-2 text-gray-400 hover:text-gray-600">✕</button>
        <h2 class="text-xl font-semibold mb-4">
          {{ editingIndex !== null ? 'Edit item' : 'Add item' }}
        </h2>


        <div class="space-y-4">
          <div>
            <label class="block mb-1">Vessel</label>
            <select v-model="form.vessel" class="w-full border px-3 py-2 rounded">
              <option disabled value="">—</option>
              <option>MV Glory</option>
              <option>MV Ocean</option>
            </select>
          </div>
          <div>
            <label class="block mb-1">Group No.</label>
            <input v-model="form.groupNo" type="text" class="w-full border px-3 py-2 rounded" />
          </div>
          <div>
            <label class="block mb-1">Name <span class="text-red-500">*</span></label>
            <input v-model="form.name" type="text" class="w-full border px-3 py-2 rounded" />
          </div>
          <div>
            <label class="block mb-1">Sort Order</label>
            <input v-model="form.sortOrder" type="text" class="w-full border px-3 py-2 rounded" />
          </div>
          <div class="flex items-center">
            <label class="mr-2">Frontpage</label>
            <input v-model="form.frontpage" type="checkbox" class="toggle" />
          </div>
        </div>

        <div class="mt-6 flex justify-end gap-2">
          <button @click="closeModal" class="px-4 py-2 bg-gray-300 rounded">Cancel</button>
          <button
            @click="submitForm"
            :disabled="!form.name"
            :class="[
              'px-4 py-2 rounded',
              form.name ? 'bg-blue-500 text-white' : 'bg-blue-100 text-white cursor-not-allowed'
            ]"
          >
            Submit
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const search = ref('')
const showModal = ref(false)
const activeDropdown = ref(null)
const editingIndex = ref(null)

const form = ref({
  vessel: '',
  groupNo: '',
  name: '',
  sortOrder: '',
  frontpage: false
})

const specs = ref([
  { vessel: 'MV Glory', groupNo: 'A1', name: 'Hull', sortOrder: '', frontpage: false },
  { vessel: 'MV Ocean', groupNo: 'B1', name: 'Machinery', sortOrder: '', frontpage: true }
])

const filteredData = computed(() =>
  specs.value.filter(item =>
    item.name.toLowerCase().includes(search.value.toLowerCase())
  )
)

function toggleDropdown(index) {
  activeDropdown.value = activeDropdown.value === index ? null : index
}

function openModal() {
  resetForm()
  editingIndex.value = null
  showModal.value = true
}

function editSpec(index) {
  form.value = { ...specs.value[index] }
  editingIndex.value = index
  showModal.value = true
  activeDropdown.value = null
}

function deleteSpec(index) {
  specs.value.splice(index, 1)
  activeDropdown.value = null
}

function closeModal() {
  showModal.value = false
}

function submitForm() {
  if (editingIndex.value !== null) {
    specs.value[editingIndex.value] = { ...form.value }
  } else {
    specs.value.push({ ...form.value })
  }
  closeModal()
}

function resetForm() {
  form.value = {
    vessel: '',
    groupNo: '',
    name: '',
    sortOrder: '',
    frontpage: false
  }
}
</script>
