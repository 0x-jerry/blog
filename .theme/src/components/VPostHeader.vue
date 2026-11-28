<script setup lang="ts">
import dayjs from 'dayjs'
import { useI18n } from '@@/lib/i18n'
import VTag from './VTag.vue'
import { computed } from 'vue'

export interface VPostHeaderProps {
  title: string
  date?: string
  tags?: readonly string[]
}

export interface VPostHeaderEmits {
  back: []
}

const props = withDefaults(defineProps<VPostHeaderProps>(), {
  date: '',
  tags: () => [],
})
const emit = defineEmits<VPostHeaderEmits>()

const { t } = useI18n()

const publishDate = computed(() =>
  props.date ? dayjs.tz(props.date).format('YYYY-MM-DD HH:mm:ss') : '',
)
</script>

<template>
  <header
    class="relative overflow-hidden border-(0 b solid bGray-1) bg-white px-4 mt-4"
  >
    <div class="flex items-center gap-2">
      <button
        type="button"
        class="inline-flex items-center gap-2 rounded-full border border-bGray-1 px-3 py-1.5 text-sm text-bGray-5 transition hover:border-bPrimary-2 hover:text-bPrimary-6"
        @click="emit('back')"
      >
        <i class="i-carbon-arrow-left text-base"></i>
      </button>
  
      <h1
        class="text-2xl font-semibold leading-tight tracking-tight text-bGray-8 break-words xl:text-4xl my-1 xl:my-4"
      >
        {{ title }}
      </h1>
    </div>

    <div
      v-if="publishDate || tags.length"
      class="flex flex-wrap items-center gap-x-5 gap-y-3"
    >
      <time
        v-if="publishDate"
        :datetime="date"
        class="inline-flex items-center gap-2 font-mono text-sm text-bGray-5"
      >
        <i class="i-carbon-calendar text-base"></i>
        {{ publishDate }}
      </time>

      <ul
        v-if="tags.length"
        class="flex flex-wrap items-center gap-2 p-0"
        :aria-label="t('menu.title.tags')"
      >
        <li class="list-none" v-for="tag in tags" :key="tag">
          <VTag :href="`/tags?t=${encodeURIComponent(tag)}`">
            {{ tag }}
          </VTag>
        </li>
      </ul>
    </div>
  </header>
</template>
