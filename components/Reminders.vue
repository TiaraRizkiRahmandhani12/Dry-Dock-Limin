<template>
  <div class="p-4 bg-white rounded-xl shadow" style="height: 200px; overflow: hidden;">
    <div class="flex justify-between items-center mb-2">
      <h2 class="text-lg font-semibold">Costs</h2>
      <button class="text-xs border rounded px-2 py-1 flex items-center gap-1 text-gray-500 hover:text-black">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
            d="M3 4a1 1 0 011-1h16a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1V4zm0 6a1 1 0 011-1h10a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1v-2zm0 6a1 1 0 011-1h7a1 1 0 011 1v2a1 1 0 01-1 1H4a1 1 0 01-1-1v-2z" />
        </svg>
        Filter
      </button>
    </div>
    <canvas ref="chartRef" class="w-full h-full"></canvas>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import Chart from 'chart.js/auto'

const chartRef = ref(null)

onMounted(() => {
  new Chart(chartRef.value, {
    type: 'bar',
    data: {
      labels: ['SDSD24', 'SDSD10', 'SDSD20'],
      datasets: [
        {
          label: 'Total Budget',
          data: [5, 2, 10],
          backgroundColor: '#2196F3',
          borderRadius: 4,
        },
        {
          label: 'Total Estimates',
          data: [40, 15, 100],
          backgroundColor: '#689F38',
          borderRadius: 4,
        },
        {
          label: 'Total Costs',
          data: [30, 14, 70],
          backgroundColor: '#E91E63',
          borderRadius: 4,
        },
      ],
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      plugins: {
        legend: {
          labels: {
            usePointStyle: true,
            pointStyle: 'circle',
            font: {
              size: 10
            }
          },
          position: 'top',
        },
      },
      scales: {
        x: {
          grid: { display: false },
          ticks: {
            font: {
              size: 10
            }
          }
        },
        y: {
          ticks: {
            beginAtZero: true,
            font: {
              size: 10
            }
          },
        },
      },
    },
  })
})
</script>

<style scoped>
canvas {
  max-height: 120px;
}
</style>
