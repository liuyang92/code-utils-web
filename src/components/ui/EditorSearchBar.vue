<script setup>
/**
 * 编辑器查找条（简洁版）：
 * - 工具栏一个搜索图标，点开内联输入框；
 * - 输入即定位第一个匹配并计数，Enter/上下箭头步进，Shift+Enter 反向，Esc 关闭。
 * - 支持双栏联动：editor（左/源码）与 editor2（右/格式化输出）。
 *   以格式化后的内容为主：editor2 有匹配时由它主导计数与步进，
 *   editor 同步跳到同序号匹配；editor2 无匹配（或未格式化）时退回左栏单栏。
 * 依赖传入的 EditorPane 组件实例（已暴露 countMatches/jumpTo）。
 */
import { ref, watch, computed, nextTick } from 'vue'
import SvgIcon from '@/components/icons/SvgIcon.vue'
import IconButton from '@/components/ui/IconButton.vue'

const props = defineProps({
  editor: { type: Object, default: null }, // 左：输入/源码
  editor2: { type: Object, default: null } // 右：输出/格式化后（主）
})

const show = ref(false)
const keyword = ref('')
const count = ref(0) // 主编辑器匹配数（决定计数与步进）
const current = ref(0)
const leftCount = ref(0)
const rightCount = ref(0)
const inputRef = ref(null)

// 格式化后的内容有匹配时以它为主
const primaryIsRight = computed(() => rightCount.value > 0)

const countText = computed(() => {
  if (!keyword.value) return ''
  if (!count.value) return '无匹配'
  const c = count.value >= 5000 ? '>5000' : String(count.value)
  return `${current.value}/${c}`
})

function recount() {
  const kw = keyword.value
  leftCount.value = props.editor?.countMatches?.(kw) || 0
  rightCount.value = props.editor2?.countMatches?.(kw) || 0
  count.value = primaryIsRight.value ? rightCount.value : leftCount.value
}

// 清除两侧编辑器残留选区（无匹配时）
function clearAll() {
  props.editor?.clearSelection?.()
  props.editor2?.clearSelection?.()
}

// 主编辑器跳到第 idx 个匹配；副编辑器尽力同步到同序号（超出则停在自身最后一个）
// 副编辑器无匹配时清除其旧高亮，避免误导
function jumpBoth(idx) {
  const kw = keyword.value
  if (!kw) return
  if (primaryIsRight.value) {
    props.editor2?.jumpTo?.(kw, idx, true)
    if (props.editor) {
      if (leftCount.value > 0) props.editor.jumpTo(kw, Math.min(idx, leftCount.value), true)
      else props.editor.clearSelection?.()
    }
  } else {
    props.editor?.jumpTo?.(kw, idx, true)
    if (props.editor2) {
      if (rightCount.value > 0) props.editor2.jumpTo(kw, Math.min(idx, rightCount.value), true)
      else props.editor2.clearSelection?.()
    }
  }
}

function refresh() {
  if (!keyword.value) {
    count.value = 0
    current.value = 0
    leftCount.value = 0
    rightCount.value = 0
    return
  }
  recount()
  if (count.value) {
    current.value = 1
    jumpBoth(1)
  } else {
    current.value = 0
    clearAll()
  }
}

watch(keyword, refresh)
watch(show, async (v) => {
  if (v) {
    await nextTick()
    inputRef.value?.focus?.()
  } else {
    keyword.value = ''
  }
})

// 每次步进都重新计数（内容可能在搜索打开后变化，如刚执行了格式化）
function step(delta) {
  if (!keyword.value) return
  recount()
  if (!count.value) {
    current.value = 0
    clearAll()
    return
  }
  current.value = ((current.value - 1 + delta + count.value) % count.value) + 1
  jumpBoth(current.value)
}
function next() {
  step(1)
}
function prev() {
  step(-1)
}
function onKeydown(e) {
  if (e.key === 'Enter') {
    e.preventDefault()
    if (e.shiftKey) prev()
    else next()
  } else if (e.key === 'Escape') {
    show.value = false
  }
}
</script>

<template>
  <div class="esearch">
    <template v-if="show">
      <input
        ref="inputRef"
        v-model="keyword"
        class="esearch__input mono"
        placeholder="查找内容…"
        @keydown="onKeydown"
      />
      <span class="esearch__count mono">{{ countText }}</span>
      <button class="esearch__btn" title="上一个（Shift+Enter）" :disabled="!count" @click="prev">
        <SvgIcon name="chevron-down" :size="13" class="esearch__up" />
      </button>
      <button class="esearch__btn" title="下一个（Enter）" :disabled="!count" @click="next">
        <SvgIcon name="chevron-down" :size="13" />
      </button>
      <button class="esearch__btn" title="关闭（Esc）" @click="show = false">
        <SvgIcon name="x" :size="13" />
      </button>
    </template>
    <IconButton v-else name="search" title="查找" @click="show = true" />
  </div>
</template>

<style scoped>
.esearch {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
}
.esearch__input {
  height: 30px;
  width: 164px;
  padding: 0 var(--space-2);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-input-bg);
  color: var(--color-text);
  font-size: var(--font-size-sm);
  outline: none;
  transition: border-color var(--transition-fast) var(--ease-out),
    box-shadow var(--transition-fast) var(--ease-out);
}
.esearch__input:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px var(--color-focus-ring);
}
.esearch__count {
  flex: none;
  min-width: 46px;
  text-align: right;
  font-size: var(--font-size-xs);
  color: var(--color-text-muted);
  font-variant-numeric: tabular-nums;
}
.esearch__btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  flex: none;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-surface);
  color: var(--color-text-secondary);
  transition: background var(--transition-fast) var(--ease-out), color var(--transition-fast) var(--ease-out);
}
.esearch__btn:hover:not(:disabled) {
  background: var(--color-info-soft);
  color: var(--color-text);
}
.esearch__btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.esearch__up {
  transform: rotate(180deg);
}
</style>
