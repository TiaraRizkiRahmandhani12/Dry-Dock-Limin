<script setup>
import { ref } from 'vue'


import Header from '~/components/Header.vue'
import Sidebar from '~/components/Sidebar.vue'
import StatusCard from '~/components/StatusCard.vue'
import NewCustomers from '~/components/NewCustomers.vue'
import SalesChart from '~/components/SalesChart.vue'
import RecentOrders from '~/components/RecentOrders.vue'
import ActiveDryDork from '~/components/activeDryDork.vue'
import Reminders from '~/components/Reminders.vue'
import SpesificationsGroup from '~/components/SpesificationsGroup.vue'
import WorkOrderMaster from '~/components/WorkOrderMaster.vue' 
import Checklist from '@/components/Checklist.vue'


const activeMenu = ref('Dashboard')


function handleMenuClick(menu) {
  activeMenu.value = menu
}
</script>

<template>
  <div>
    <!-- Header -->
    <Header />

    <div class="container lg:grid lg:grid-cols-12 lg:gap-10">
      <!-- Sidebar -->
      <Sidebar
        class="sticky top-[65px] hidden h-[calc(100vh-65px)] py-5 lg:col-span-3 lg:block"
        @menu-click="handleMenuClick"
      />

      <!-- Main Section -->
      <main class="py-5 lg:col-span-6">
        <!-- Dashboard Content -->
        <template v-if="activeMenu === 'Dashboard'">
          <StatusCard />
          <NewCustomers />
          <SalesChart />
          <RecentOrders />
        </template>

        <template v-else-if="activeMenu === 'Spesifications Group'">
          <SpesificationsGroup />
        </template>

        <template v-else-if="activeMenu === 'Work Order Master'">
          <WorkOrderMaster />
        </template>

        <template v-else-if="activeMenu === 'Checklist'">
          <Checklist />
        </template>


        <!-- Fallback jika belum tersedia -->
        <template v-else>
          <p class="text-gray-500">Halaman {{ activeMenu }} belum tersedia.</p>
        </template>
      </main>

      <!-- Sidebar Kanan -->
      <div class="hidden py-5 lg:col-span-3 lg:block">
        <ActiveDryDork />
        <hr class="my-5" />
        <Reminders />
      </div>
    </div>
  </div>
</template>
