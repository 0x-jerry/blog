<script lang="ts" setup>
import { type Header } from 'vitepress'
import VLink from './VLink.vue'
import NavComp from './VNavComp.vue'

interface VNavCompProps {
  headers: Header[]
  active?: Header
  child?: boolean
}

const props = defineProps<VNavCompProps>()

function isActive(header: Header) {
  return props.active?.slug === header.slug
}
</script>

<template>
  <ul>
    <li v-for="header in headers" class="truncate">
      <VLink class="inline!" :href="header.link" theme="gray" :active="isActive(header)">
        {{ header.title }}
      </VLink>
      <NavComp v-if="header.children" :headers="header.children" :active="active" child />
    </li>
  </ul>
</template>

<style lang="less" scoped>
li {
  margin-bottom: 4px;

  &:last-child {
    margin-bottom: 0;
  }

  ul {
    margin-top: 4px;
  }
}

ul {
  padding-left: 0;
}

li {
  ul {
    padding-left: 1rem;
  }
}
</style>
