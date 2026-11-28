<script lang="ts" setup>
import { toFixed } from '@0x-jerry/utils'
import { useEventListener, useResizeObserver } from '@vueuse/core'
import { type Header } from 'vitepress'
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import VNavComp from './VNavComp.vue'

interface VArticleNavProps {
  headers: Header[]
}

const props = defineProps<VArticleNavProps>()

const activeAnchor = ref<Header>()
const checkOffsetTop = 200

const scrollContainerEl = ref<HTMLElement | null>()

const percentage = ref('0%')

const windowTarget = computed(() => (import.meta.env.SSR ? undefined : window))

useEventListener(scrollContainerEl, 'scroll', calcActiveAnchor, { passive: true })
useEventListener(windowTarget, 'hashchange', () => scrollToHash(location.hash))
useResizeObserver(scrollContainerEl, calcActiveAnchor)

onMounted(() => {
  scrollContainerEl.value = document.getElementById('default-layout') ?? undefined

  nextTick(() => {
    if (location.hash) scrollToHash(location.hash)
    calcActiveAnchor()
  })
})

watch(() => props.headers, calcActiveAnchor)

function calcActiveAnchor() {
  activeAnchor.value = calcTheLatestAnchor(props.headers) ?? props.headers.at(0)
  percentage.value = calcPercentage()
}

function calcPercentage() {
  const container = scrollContainerEl.value

  if (!container || container.scrollHeight <= container.clientHeight) return '0%'

  const maxScroll = container.scrollHeight - container.clientHeight
  const progress = Math.min(100, Math.max(0, (container.scrollTop / maxScroll) * 100))

  return `${toFixed(progress, 2)}%`
}

function scrollToHash(hash: string) {
  if (!hash || hash === '#') return

  try {
    const id = decodeURIComponent(hash.slice(1))
    document.getElementById(id)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  } catch {}
}

function handleNavClick(event: MouseEvent) {
  if (!(event.target instanceof Element)) return

  const hash = event.target.closest<HTMLAnchorElement>('a[href^="#"]')?.getAttribute('href')
  if (hash) scrollToHash(hash)
}

function calcTheLatestAnchor(headers: Header[]): Header | undefined {
  for (const header of [...headers].reverse()) {
    if (header.children.length) {
      const anchor = calcTheLatestAnchor(header.children)
      if (anchor) return anchor
    }

    const target = getAnchorElement(header)
    const top = target?.getBoundingClientRect().top ?? Number.POSITIVE_INFINITY

    if (top < checkOffsetTop) {
      return header
    }
  }
}

function getAnchorElement(header: Header) {
  try {
    return document.getElementById(decodeURIComponent(header.link.slice(1)))
  } catch {
    return null
  }
}
</script>

<template>
  <div
    class="v-article-nav"
    :style="{ '--scroll-progress': percentage }"
    @click="handleNavClick"
  >
    <VNavComp :headers="headers" :active="activeAnchor" />
  </div>
</template>

<style lang="less" scoped>
.v-article-nav {

  &::before,
  &::after {
    content: '';
    position: absolute;
    left: -1px;
    top: 0;

    width: 1px;
    height: 100%;
    --uno: bg-bGray-2;
  } 
  
  &::after {
    z-index: 1;
    height: var(--scroll-progress, 0px);
    --uno: bg-bPrimary;
  }
}
</style>
