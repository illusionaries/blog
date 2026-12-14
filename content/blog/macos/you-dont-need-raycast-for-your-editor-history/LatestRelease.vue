<script setup lang="ts">
import { watchEffect, onWatcherCleanup, ref } from 'vue'

const props = defineProps<{
  owner: string
  repo: string
}>()

const release = ref<{
  html_url: string
  name: string
}>()

watchEffect(async () => {
  const controller = new AbortController()
  release.value = await fetch(
    `https://api.github.com/repos/${props.owner}/${props.repo}/releases/latest`,
    { signal: controller.signal },
  ).then((res) => res.json())
  onWatcherCleanup(() => controller.abort())
})
</script>

<template>
  <p>
    Latest Release:
    <a
      :href="release?.html_url ?? `https://github.com/${owner}/${repo}/releases/latest`"
      target="_blank"
      >{{ release?.name ?? `${owner}/${repo}` }}</a
    >
  </p>
</template>
