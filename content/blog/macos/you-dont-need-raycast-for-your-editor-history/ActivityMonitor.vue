<script setup lang="ts">
import { RAYCAST_MEMORY } from './raycast-memory'
import {
  InformationCircleIcon,
  XCircleIcon,
  EllipsisHorizontalCircleIcon,
  MagnifyingGlassIcon,
} from '@heroicons/vue/24/outline'

import { ChevronDownIcon, XCircleIcon as XCircleIconSolid } from '@heroicons/vue/16/solid'
</script>

<template>
  <div w-full box-border overflow-x-scroll p-x-4 p-t-2 p-b-8 select-none>
    <div w-250 shadow-xl class="shadow-black/10" rounded-2xl bg-white dark:bg-truegray-900>
      <!-- title -->
      <div flex="~ items-center justify-between" p-y-2 p-x-4 gap-2 text-sm>
        <div flex="~ items-center gap-6">
          <!-- traffic lights -->
          <div flex gap-2>
            <div
              w-3.5
              h-3.5
              rounded-full
              bg-red-400
              dark:g-red-500
              border-solid
              border-1px
              border-x-red-600
              border-y-red-500
              dark:border-x-red-400
              dark:border-y-red-300></div>
            <div
              w-3.5
              h-3.5
              rounded-full
              bg-yellow-400
              dark:bg-yellow-500
              border-solid
              border-1px
              border-x-yellow-600
              border-y-yellow-500
              dark:border-x-yellow-400
              dark:border-y-yellow-300></div>
            <div
              w-3.5
              h-3.5
              rounded-full
              bg-green-400
              dark:bg-green-500
              border-solid
              border-1px
              border-x-green-600
              border-y-green-500
              dark:border-x-green-400
              dark:border-y-green-300></div>
          </div>
          <!-- window title -->
          <div>
            <span block text-sm font-bold>Activity Monitor</span>
            <span block color-gray-500 dark:color-truegray-400 text-xs>All Processes</span>
          </div>
        </div>
        <div flex="~ gap-2">
          <div class="item-group">
            <div class="item">
              <XCircleIcon class="h-1.5em disabled" />
            </div>
            <div class="item">
              <InformationCircleIcon class="h-1.5em disabled" />
            </div>
          </div>
          <div class="item-group">
            <div class="item" gap-0.5>
              <EllipsisHorizontalCircleIcon class="h-1.5em" />
              <ChevronDownIcon class="h-1em" />
            </div>
          </div>
          <div class="item-group">
            <div class="item">CPU</div>
            <div class="item selected">Memory</div>
            <div class="item">Power</div>
            <div class="item">Disk</div>
            <div class="item">Network</div>
          </div>
        </div>
        <div
          class="item-group"
          self-stretch
          flex="~ items-center gap-2"
          w-50
          color-gray-500
          dark:color-truegray-400
          px-2>
          <MagnifyingGlassIcon cursor-unset class="h-1.3em" />
          <div flex-1 cursor-text>raycast</div>
          <XCircleIconSolid class="h-1em" />
        </div>
      </div>

      <div p-x-3 p-b-3>
        <table text-xs border-unset>
          <thead>
            <tr>
              <th text-align-left>Process Name</th>
              <th text-align-right flex="~ items-center gap-1 justify-end" font-semibold>
                Memory <ChevronDownIcon class="h-1em" />
              </th>
              <th text-align-right>Threads</th>
              <th text-align-right>Ports</th>
              <th text-align-right>PID</th>
              <th text-align-left>User</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td colspan="6" relative class="px-0! py-0! h-0.5! bg-transparent!">
                <!-- the divider -->
                <div absolute left--3 h-0.5 right--3 class="bg-black/10 dark:bg-white/10"></div>
              </td>
            </tr>
            <tr
              v-for="{ processName, memory, threads, ports, pid, user } in RAYCAST_MEMORY"
              :key="processName">
              <td text-align-left>{{ processName }}</td>
              <td text-align-right>{{ memory }}</td>
              <td text-align-right>{{ threads }}</td>
              <td text-align-right>{{ ports }}</td>
              <td text-align-right>{{ pid }}</td>
              <td text-align-left>{{ user }}</td>
            </tr>
            <tr v-for="i in 10 - RAYCAST_MEMORY.length" :key="`stub-${i}`">
              <td aria-hidden color-transparent>STUB</td>
              <td aria-hidden color-transparent>STUB</td>
              <td aria-hidden color-transparent>STUB</td>
              <td aria-hidden color-transparent>STUB</td>
              <td aria-hidden color-transparent>STUB</td>
              <td aria-hidden color-transparent>STUB</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<style>
.item-group {
  --at-apply: 'px-1 py-1 rounded-full gap-1 bg-white dark:bg-truegray-800 border-1 border-solid';
  --at-apply: 'border-t-black/10 border-l-black/15 border-r-black/15 border-b-black/5';
  --at-apply: 'dark:border-t-white/10 dark:border-l-white/2 dark:border-r-white/2 dark:border-b-white/10';
  display: inline-grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  width: max-content;
  box-shadow: rgba(0, 0, 0, 0.05) 1px 1px 20px;
}

.item-group > .item {
  --at-apply: 'rounded-full px-1.5 py-1.5 flex flex-items-center flex-justify-center';
}

.item-group > .item.selected {
  --at-apply: 'bg-black/5 dark:bg-white/10';
}

.disabled {
  opacity: 0.3;
}

th,
td {
  padding: 0.5em 1em !important;
  background-color: transparent !important;
  border: unset !important;
  font-weight: normal !important;
}

tr {
  border: unset !important;
}

tr:nth-child(odd) td {
  --at-apply: 'bg-black/3! dark:bg-white/3!';
}

tr td:first-child {
  border-top-left-radius: 8px !important;
  border-bottom-left-radius: 8px !important;
}

tr td:last-child {
  border-top-right-radius: 8px !important;
  border-bottom-right-radius: 8px !important;
}

th {
  position: relative;
}

th::after {
  content: '';
  position: absolute;
  top: 20%;
  bottom: 20%;
  display: block;
  right: 0;
  width: 2px;
  border-radius: 1px;
  cursor: col-resize;
  --at-apply: 'bg-black/10 dark:bg-white/10';
}
</style>
