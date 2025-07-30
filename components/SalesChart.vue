<template>
  <div class="mt-5">

    <h2 class="text-2xl font-bold mb-4">Jobs Awaiting Dock</h2>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">

      <div v-for="(column, idx) in groupedJobs" :key="idx" class="bg-white p-4 rounded-lg shadow">
        <div class="flex justify-between items-center mb-3">
          <h3 class="text-sm font-semibold text-gray-600">{{ column.label }}</h3>
          <button class="text-gray-400 text-xl hover:text-black">+</button>
        </div>

        <div v-for="(job, i) in column.jobs" :key="i"
          @click="selectJob(job)"
          class="flex items-start gap-3 bg-gray-100 p-3 rounded mb-2 cursor-pointer hover:bg-gray-200"
        >
          <img :src="job.image" alt="" class="w-10 h-10 object-cover rounded" />
          <div>
            <p class="font-semibold text-sm">{{ job.title }}</p>
            <p class="text-xs text-gray-500">{{ job.code }}</p>
            <span class="inline-block mt-1 text-xs bg-gray-300 text-gray-800 px-2 py-0.5 rounded">
              {{ job.tag }}
            </span>
          </div>
        </div>
      </div>

    </div>



<!-- Modal -->
<div
  v-if="selectedJob"
  class="fixed inset-0 bg-black bg-opacity-30 flex items-center justify-center z-50"
>
  <div class="bg-white p-6 rounded-lg shadow-lg w-full max-w-md relative">
    <button @click="selectedJob = null"
      class="absolute top-2 right-2 text-gray-500 hover:text-black text-lg"
    >×</button>

    <h4 class="font-semibold text-lg mb-2">{{ selectedJob.title }}</h4>

    <img :src="selectedJob.image" alt="" class="w-full h-40 object-cover rounded mb-3" />

    <p class="text-sm text-gray-600 mb-1"><strong>Code:</strong> {{ selectedJob.code }}</p>
    <p class="text-sm text-gray-600 mb-2"><strong>Tag:</strong> {{ selectedJob.tag }}</p>
    <textarea
      v-model="selectedJob.description"
      class="w-full border px-3 py-2 rounded text-sm text-gray-600 mb-2 resize-none focus:outline-none focus:ring focus:border-blue-300"
      rows="3"
      placeholder="Tambahkan deskripsi..."
    ></textarea>
  </div>
</div>

  </div>
</template>



<script setup>
import { ref } from 'vue'

const selectedJob = ref(null)

const selectJob = (job) => {
  selectedJob.value = job
}


const groupedJobs = [

  {
    label: 'SDSD24',
    jobs: [
      {
        title: '5 Monthly check of Auxiliary engine',
        code: 'C001',
        tag: 'PMS Job',
        image: '/images/kapal1.jpg',
        description: ''
      },
      {
        title: '3 Month Routine Check and Inspection El. Motor',
        code: 'C001.003',
        tag: 'UPM Job',
        image: '/images/kapal2.jpeg',
        description: ''
      }
    ]
  },

  {
    label: 'SDSD10',
    jobs: [
      {
        title: '2 Months Routine for Greasing of Anchor Windlass/Towing Winch',
        code: 'C001.002',
        tag: 'PMS Job',
        image: '/images/kapal1.jpg',
        description: ''
      },
      {
        title: 'Decking Eng',
        code: 'UYU789',
        tag: 'Time',
        image: '/images/kapal4.jpg',
        description: ''
      }
    ]
  },

  {
    label: 'SDSD20',
    jobs: [
      {
        title: '3 Month Routine Check and Inspection El. Motor',
        code: 'C001.004',
        tag: 'Dock Job',
        image: '/images/kapal2.jpeg',
        description: ''
      },
      {
        title: 'Sub Job 5',
        code: 'C001.004',
        tag: 'Dock Job',
        image: '/images/ocean.jpg',
        description: ''
      }
    ]
  }

]
</script>
