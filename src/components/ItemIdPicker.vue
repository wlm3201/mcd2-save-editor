<script setup>
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { iconUrl } from '../lib/files.js'
import { t, classLabel, classColor } from '../lib/i18n.js'

const props = defineProps({ options: Array })
const emit = defineEmits(['select', 'close'])
const q = ref('')
// Single-choice rarity filter: all / normal / unique.
const KINDS = [
  ['all', 'common.all'],
  ['normal', 'idpicker.normal'],
  ['unique', 'idpicker.unique'],
]
const kind = ref('all')
function onKey(e) {
  if (e.key === 'Escape') emit('close')
}
onMounted(() => window.addEventListener('keydown', onKey))
onUnmounted(() => window.removeEventListener('keydown', onKey))
const filtered = computed(() => {
  const text = q.value.trim().toLowerCase()
  return (props.options || []).filter((o) => {
    if (kind.value === 'unique' && !o.unique) return false
    if (kind.value === 'normal' && o.unique) return false
    if (!text) return true
    return [o.name, o.zhName, o.id].some((v) =>
      String(v || '')
        .toLowerCase()
        .includes(text),
    )
  })
})
</script>

<template>
  <div class="modal-backdrop" @click.self="emit('close')">
    <div class="modal-card" role="dialog" aria-modal="true" :aria-label="t('idpicker.title')">
      <div class="modal-head">
        <h3>{{ t('idpicker.title') }}</h3>
        <button class="iconbtn" :aria-label="t('common.close')" @click="emit('close')">✕</button>
      </div>
      <div class="unique-controls">
        <input
          v-model="q"
          type="search"
          :placeholder="t('idpicker.search')"
          :aria-label="t('idpicker.search')"
        />
        <div class="filter-group" role="radiogroup" :aria-label="t('idpicker.kindFilter')">
          <button
            v-for="[value, label] in KINDS"
            :key="value"
            class="tierbtn"
            :class="{ on: kind === value }"
            type="button"
            role="radio"
            :aria-checked="kind === value"
            @click="kind = value"
          >
            {{ t(label) }}
          </button>
        </div>
      </div>
      <div class="id-list">
        <p v-if="!filtered.length" class="muted">{{ t('idpicker.empty') }}</p>
        <button
          v-for="o in filtered"
          :key="o.id"
          class="id-card"
          :class="{ current: o.current }"
          type="button"
          :title="o.id"
          @click="emit('select', o)"
        >
          <img v-if="o.icon" class="id-ico" :src="iconUrl(o.icon)" alt="" />
          <div class="id-text">
            <div class="id-name">
              {{ o.zhName || o.name }}
              <span v-if="o.unique" class="tag id-unique">{{ t('idpicker.unique') }}</span>
              <span v-if="o.current" class="tag id-current">{{ t('idpicker.current') }}</span>
              <span
                v-for="a in o.classes"
                :key="a"
                class="archtag"
                :style="{ '--tag-color': classColor(a) }"
                >{{ classLabel(a) }}</span
              >
            </div>
            <div class="id-tag">{{ o.id }}</div>
          </div>
        </button>
      </div>
    </div>
  </div>
</template>
