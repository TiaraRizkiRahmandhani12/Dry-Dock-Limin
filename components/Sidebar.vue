<template>
  <aside>
    <div
      class="flex h-full w-full flex-col gap-5 overflow-y-auto rounded-md border bg-card pb-5 scrollbar-thin scrollbar-thumb-input scrollbar-thumb-rounded-md"
    >
      <SidebarItem :links="menu" @menu-click="$emit('menu-click', $event)" />

      <div class="mt-auto">
        <SidebarItem :links="bottomMenu" @menu-click="$emit('menu-click', $event)" />
      </div>
    </div>
  </aside>
</template>

<script setup lang="ts">
  const bottomMenu = [
    {
      title: "Settings",
      icon: "heroicons:cog-8-tooth",
    },
    {
      title: "Help",
      icon: "heroicons:question-mark-circle",
    },
    {
      title: "Logout",
      icon: "heroicons:arrow-left-on-rectangle",
    },
  ];
  const menu = [
    {
      title: "Dashboard",
      icon: "heroicons:home",
    },
    {
      title: "Spesifications Group",
      icon: "heroicons:user-group",
    },

    {
      title: "Work Order Master",
      icon: "heroicons:shopping-cart",
    },
    {
      title: "Checklist",
      icon: "heroicons:cube",
    },
    {
      title: "Dry Docks",
      icon: "heroicons:user",
    },
  ];
</script>
