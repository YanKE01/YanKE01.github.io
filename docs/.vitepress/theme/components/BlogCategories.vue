<script setup lang="ts">
import { reactive } from 'vue'
import type { Category } from '../../../posts.data'

const props = defineProps<{
  categories: Category[]
  active: string | null
}>()

const emit = defineEmits<{ select: [id: string] }>()

// Sub-categories start collapsed; a category is shown open when the user expanded it
// or when the selected category is inside it.
const expanded = reactive(new Set<string>())
const isOpen = (id: string) =>
  expanded.has(id) || (!!id && !!props.active && props.active.startsWith(id + '/'))
const toggle = (id: string) => {
  if (isOpen(id)) expanded.delete(id)
  else expanded.add(id)
}
const select = (category: Category) => {
  if (category.children.length) expanded.add(category.id)
  emit('select', category.id)
}
</script>

<template>
  <ul class="category-list">
    <li v-for="category in categories" :key="category.id">
      <div class="row">
        <button
          v-if="category.children.length"
          type="button"
          class="toggle"
          :aria-expanded="isOpen(category.id)"
          :aria-label="(isOpen(category.id) ? '收起' : '展开') + category.title"
          @click="toggle(category.id)"
        >
          <span class="chevron" aria-hidden="true" />
        </button>
        <span v-else class="toggle-space" aria-hidden="true" />
        <button type="button" class="item" :aria-pressed="active === category.id" @click="select(category)">
          <span>{{ category.title }}</span>
          <span class="count">{{ category.count }}</span>
        </button>
      </div>
      <BlogCategories
        v-if="category.children.length && isOpen(category.id)"
        class="children"
        :categories="category.children"
        :active="active"
        @select="emit('select', $event)"
      />
    </li>
  </ul>
</template>

<style scoped>
.category-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.category-list > li + li {
  margin-top: 2px;
}

.row {
  display: flex;
  align-items: center;
}

.toggle,
.toggle-space {
  flex: none;
  width: 18px;
  height: 26px;
}

.toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  color: var(--vp-c-text-3);
}

.toggle:hover {
  color: var(--vp-c-text-1);
}

.chevron {
  width: 6px;
  height: 6px;
  border-right: 1.5px solid currentColor;
  border-bottom: 1.5px solid currentColor;
  transform: rotate(-45deg);
  transition: transform 0.15s;
}

.toggle[aria-expanded="true"] .chevron {
  transform: rotate(45deg);
}

.category-list .item {
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  width: 100%;
  padding: 5px 10px;
  border-radius: 6px;
  color: var(--vp-c-text-2);
  font-size: 14px;
  text-align: left;
}

.category-list .item:hover,
.category-list .item[aria-pressed="true"] {
  background: var(--vp-c-default-soft);
  color: var(--vp-c-text-1);
}

.category-list .item[aria-pressed="true"] {
  background: var(--vp-c-brand-soft);
  color: var(--vp-c-brand-1);
  font-weight: 600;
}

.count {
  color: var(--vp-c-text-2);
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}

.children {
  margin: 2px 0 4px 14px;
  padding-left: 6px;
  border-left: 1px solid var(--vp-c-divider);
}
</style>
