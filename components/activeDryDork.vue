<template>
  <div class="card">
    <h2 class="text-2xl font-semibold mb-4">Active Dry Docks</h2>
    <canvas ref="donutCanvas" />
    <div class="legend mt-4 flex flex-wrap justify-start gap-4 text-xs">
      <div
        v-for="(label, index) in chartData.labels"
        :key="index"
        class="flex items-center gap-2 min-w-[120px]"
      >
        <span
          class="w-3 h-3 rounded-full inline-block"
          :style="{ backgroundColor: chartData.datasets[0].backgroundColor[index] }"
        ></span>
        {{ label }} {{ chartData.datasets[0].data[index] }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import Chart from 'chart.js/auto'

const donutCanvas = ref(null)

const chartData = {
  labels: ['Open', 'In Progress', 'On Hold', 'Complete', ''],
  datasets: [
    {
      data: [3.004, 3.002, 3.003, 2.004, 789],
      backgroundColor: ['#2196F3', '#689F38', '#E91E63', '#03A9F4', '#B3832F'],
      cutout: '50%',
    },
  ],
}

onMounted(() => {
  new Chart(donutCanvas.value, {
    type: 'doughnut',
    data: chartData,
    options: {
      plugins: {
        legend: {
          display: false,
        },
      },
    },
  })
})
</script>

<style scoped>
.card {
  @apply bg-white rounded-xl shadow p-6 w-full max-w-md;
}
</style>
