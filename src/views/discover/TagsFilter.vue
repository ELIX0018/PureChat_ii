<template>
  <div class="tags-filter">
    <div class="tags-filter__header">
      <span class="tags-filter__label">标签筛选：</span>
      <ElButton type="text" size="small" @click="handleClearAll" v-if="selectedTags.length > 0">
        清除全部
      </ElButton>
    </div>
    <div class="tags-filter__tags">
      <ElTag
        v-for="tag in allTags"
        :key="tag"
        :type="isSelected(tag) ? 'primary' : 'info'"
        :effect="isSelected(tag) ? 'dark' : 'plain'"
        class="tag-item"
        @click="toggleTag(tag)"
      >
        {{ tag }}
      </ElTag>
    </div>
  </div>
</template>

<script setup lang="ts">
defineOptions({
  name: "TagsFilter",
})

interface Props {
  allTags: string[]
  selectedTags: string[]
}

const props = defineProps<Props>()

interface Emits {
  (e: "update:selectedTags", tags: string[]): void
  (e: "change", tags: string[]): void
}

const emit = defineEmits<Emits>()

const isSelected = (tag: string) => {
  return props.selectedTags.includes(tag)
}

const toggleTag = (tag: string) => {
  let newSelectedTags: string[]
  if (isSelected(tag)) {
    newSelectedTags = props.selectedTags.filter((t) => t !== tag)
  } else {
    newSelectedTags = [...props.selectedTags, tag]
  }
  emit("update:selectedTags", newSelectedTags)
  emit("change", newSelectedTags)
}

const handleClearAll = () => {
  emit("update:selectedTags", [])
  emit("change", [])
}
</script>

<style lang="scss" scoped>
.tags-filter {
  padding: 12px 16px;
  background: var(--color-body-bg);
  border-bottom: 1px solid var(--color-border-default);

  &__header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 8px;
  }

  &__label {
    font-size: 14px;
    color: var(--color-text-secondary);
    font-weight: 500;
  }

  &__tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }
}

.tag-item {
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 13px;

  &:hover {
    transform: translateY(-1px);
  }
}
</style>
