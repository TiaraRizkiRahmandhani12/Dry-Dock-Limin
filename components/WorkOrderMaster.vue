<template>
  <div class="p-6">

    <div class="flex justify-between items-center mb-6">
      <h1 class="text-2xl font-bold">Work Order Master</h1>
      <div class="flex gap-2">
        <button class="px-4 py-1 bg-blue-500 text-white rounded-md font-medium">Minimal</button>
        <button class="px-4 py-1 border rounded-md font-medium">Details</button>
        <button class="px-4 py-1 border rounded-md font-medium">Add to Spec</button>
      </div>
    </div>

    
    <div class="flex justify-between items-center mb-4">
      <input type="text" placeholder="Search" class="border px-4 py-2 rounded-md w-full max-w-sm" v-model="searchQuery" />
      <div class="flex items-center gap-2">
        <button class="border px-3 py-2 rounded-md text-sm text-gray-600">Filter by</button>
        <button class="bg-blue-500 text-white px-4 py-2 rounded-md text-sm" @click="showForm = true">+ Add</button>
      </div>
    </div>

    <h2 class="text-lg font-semibold mb-3">General</h2>

    
    <div class="space-y-3">
      <div v-for="(ord, idx) in filteredOrders" :key="idx" class="flex justify-between items-center p-3 rounded-lg border hover:shadow-sm transition">
        <div class="flex gap-4 items-center">
          <img :src="ord.image" class="w-12 h-12 rounded-md object-cover" alt="thumbnail" />
          <div>
            <p class="text-xs text-blue-600 font-semibold uppercase">{{ ord.label }}</p>
            <p class="text-sm font-medium">{{ ord.title }}</p>
            <p class="text-xs text-gray-500">{{ ord.code }}</p>
          </div>
        </div>
        <div class="relative">
          <button @click="toggleMenu(idx)">⋯</button>
          <div v-if="openMenu === idx" class="absolute right-0 mt-2 bg-white border rounded shadow-md z-10">
            <button class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100">Edit</button>
          </div>
        </div>
      </div>
    </div>


    <div v-if="showForm" class="fixed inset-0 bg-black bg-opacity-40 flex justify-center items-center z-50">
      <div class="bg-white p-6 rounded-lg w-full max-w-3xl max-h-[90vh] overflow-y-auto relative">
        <h2 class="text-xl font-bold mb-4 text-center">Add Item</h2>

       
        <form @submit.prevent="submitForm" class="grid grid-cols-2 gap-4">
          <div>
            <label class="text-sm font-medium">Vessel Name</label>
            <select class="w-full border rounded px-3 py-2" v-model="form.vessel">
              <option value="" disabled>-- Select --</option>
              <option>My Glory</option>
              <option>Ocean Blue</option>
            </select>
          </div>
          <div>
            <label class="text-sm font-medium">Machinery Group</label>
            <select class="w-full border rounded px-3 py-2" v-model="form.group">
              <option disabled value="">-- Select --</option>
              <option>Engine</option>
              <option>Electrical</option>
            </select>
          </div>
          <div>
            <label class="text-sm font-medium">Machinery</label>
            <select v-model="form.machinery" class="w-full border rounded px-3 py-2">
              <option value="" disabled>-- Select --</option>
              <option>Motor</option>
              <option>Pump</option>
            </select>
          </div>
          <div>
            <label class="text-sm font-medium">Job Code</label>
            <input type="text" v-model="form.jobCode" class="w-full border rounded px-3 py-2" />
          </div>
          <div>
            <label class="text-sm font-medium">Job Name <span class="text-red-500">*</span></label>
            <input type="text" required v-model="form.jobName" class="w-full border rounded px-3 py-2" />
          </div>
          <div>
            <label class="text-sm font-medium">Job Category</label>
            <select class="w-full border rounded px-3 py-2" v-model="form.jobCategory">
              <option value="" disabled>-- Select --</option>
              <option>Routine</option>
              <option>Repair</option>
            </select>
          </div>
          <div>
            <label class="text-sm font-medium">Job Type</label>
            <select v-model="form.jobType" class="w-full border rounded px-3 py-2">
              <option disabled value="">-- Select --</option>
              <option>PMS</option>
              <option>Docking</option>
            </select>
          </div>
          <div>
            <label class="text-sm font-medium">Specification Group <span class="text-red-500">*</span></label>
            <select required class="w-full border rounded px-3 py-2" v-model="form.specGroup">
              <option value="" disabled>-- Select --</option>
              <option>Spec 1</option>
              <option>Spec 2</option>
            </select>
          </div>
        </form>

        
        <div class="flex justify-end mt-6 gap-2">
          <button @click="showForm = false" class="border px-4 py-2 rounded-md">Cancel</button>
          <button @click="submitForm" class="bg-blue-500 text-white px-4 py-2 rounded-md">Save</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'


const searchQuery = ref('')
const openMenu = ref(null)
const showForm = ref(false)


const form = ref({
  vessel: '', group: '', machinery: '', jobCode: '',
  jobName: '', jobCategory: '', jobType: '', specGroup: ''
})


const orders = ref([
  { image: '/images/my_glory.jpg', label: 'PMS JOB', title: '3 Month Routine Check and Inspection El. Motor', code: 'C001' },
  { image: '/images/kapal1.jpg', label: 'DOCK JOB', title: '6 Months Routine Check and Operate The Electro Hydraulic Controls', code: 'C002' },
  { image: '/images/ocean.jpg', label: 'PMS JOB', title: '3 Month Routine Check and Inspection El. Motor', code: 'C003' },
])

const toggleMenu = (i) => openMenu.value = openMenu.value === i ? null : i

const filteredOrders = computed(() => {
  return orders.value.filter(o => o.title.toLowerCase().includes(searchQuery.value.toLowerCase()))
})


function submitForm() {
  if (form.value.jobName && form.value.specGroup) {
    orders.value.push({
      image: '/images/ocean.jpg',
      label: form.value.jobType?.toUpperCase() + ' JOB',
      title: form.value.jobName,
      code: 'C' + String(orders.value.length + 1).padStart(3, '0'),
    })
    showForm.value = false
    form.value = { vessel: '', group: '', machinery: '', jobCode: '', jobName: '', jobCategory: '', jobType: '', specGroup: '' }
  } else {
    alert('Please fill the required fields.')
  }
}
</script>
