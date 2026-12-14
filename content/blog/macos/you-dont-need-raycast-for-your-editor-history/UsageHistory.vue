<script setup lang="ts">
import { RAYCAST_COMMANDS } from './raycast-commands'

const sortedHistory = RAYCAST_COMMANDS.sort((a, b) => b.number - a.number)
</script>

<template>
  <div grid="~ cols-[auto_1fr] gap-x-2 gap-y-1">
    <template v-for="{ name, number } in sortedHistory" :key="name">
      <div text-xs color-gray-500 dark:color-truegray-400 text-align-end>{{ name }}</div>
      <div p-r-100px>
        <div
          relative
          h-full
          pr-2
          :style="{ width: `${(number / sortedHistory[0]!.number) * 100}%` }"
          flex="~ items-center">
          <div w-full class="h-20%" bg-primary></div>
          <span
            block
            absolute
            text-xs
            class="left-100% color-gray-500 dark:color-truegray-400"
            no-wrap
            >{{ number }}</span
          >
        </div>
      </div>
    </template>
  </div>
</template>
