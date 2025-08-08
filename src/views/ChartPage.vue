<script setup>
import { ref, onMounted, computed } from 'vue'
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, BarElement, BarController, CategoryScale, LinearScale, Legend, Tooltip } from 'chart.js'

ChartJS.register(BarElement, BarController, CategoryScale, LinearScale, Legend, Tooltip)

const labels = ref([])
const totalApprovedAmounts = ref([])
const totalSpends = ref([])
const chartData = ref({
  labels: [],
  datasets: []
})

const chartOptions = {
  responsive: true,
  plugins: {
    legend: {
      position: 'top',
    },
  },
  scales: {
    y: {
      beginAtZero: true,
    },
  },
}

onMounted(async () => {
  const res = await fetch('http://localhost:3000/users')
  const users = await res.json()

  labels.value = users.map(user => user.name)
  totalApprovedAmounts.value = users.map(user => user.totalApprovedAmount)
  totalSpends.value = users.map(user => user.totalSpend)

  chartData.value = {
    labels: labels.value,
    datasets: [
      {
        label: 'Total Approved Amount',
        data: totalApprovedAmounts.value,
        backgroundColor: 'rgba(54, 162, 235, 0.7)',
      },
      {
        label: 'Total Spend',
        data: totalSpends.value,
        backgroundColor: 'rgba(255, 99, 132, 0.7)',
      },
    ],
  }
})
</script>

<template>
<div class="flex justify-center items-center  ">
  <div class="w-full max-w-4xl p-4 border-md shadow bg-orange-200">
    <Bar :data="chartData" :options="chartOptions" />
  </div>
</div>
</template>
