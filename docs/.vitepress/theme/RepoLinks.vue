<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useData } from 'vitepress'

const FIRMWARE_REPO = '78/xiaozhi-esp32'
const FIRMWARE_URL = `https://github.com/${FIRMWARE_REPO}`
const DOCS_REPO_FALLBACK = '78/xiaozhi-docs'

const props = defineProps<{ screen?: boolean }>()

const { lang, page, theme } = useData()
const zh = computed(() => lang.value.startsWith('zh'))
const open = ref(false)
const trigger = ref<HTMLButtonElement>()

const docsUrl = computed(() =>
  theme.value.editLink?.pattern?.replace(/\/edit\/[^/]+\/docs\/:path$/, '')
  || `https://github.com/${DOCS_REPO_FALLBACK}`
)
const docsRepoSlug = computed(() => {
  const match = /^https?:\/\/github\.com\/([^/]+\/[^/]+)\/?$/.exec(docsUrl.value)
  return match?.[1] || DOCS_REPO_FALLBACK
})

const firmwareNavLabel = computed(() => (zh.value ? '开源固件' : 'Firmware'))
const docsNavLabel = computed(() => (zh.value ? '文档源码' : 'Docs Repo'))
const firmwareFullLabel = computed(() =>
  zh.value ? `开源固件 · ${FIRMWARE_REPO}` : `Firmware · ${FIRMWARE_REPO}`
)
const docsFullLabel = computed(() =>
  zh.value ? `文档源码 · ${docsRepoSlug.value}` : `Docs Repo · ${docsRepoSlug.value}`
)

watch(() => page.value.relativePath, () => { open.value = false })

function close() {
  open.value = false
  trigger.value?.focus()
}
</script>

<template>
  <div v-if="props.screen" class="repo-screen">
    <a class="repo-screen-link repo-screen-primary" :href="FIRMWARE_URL" :title="FIRMWARE_REPO" target="_blank" rel="noopener">
      <span class="repo-screen-label">
        <svg class="repo-github-icon" viewBox="0 0 16 16" width="15" height="15" aria-hidden="true">
          <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
        </svg>
        <span>{{ firmwareFullLabel }}</span>
      </span>
    </a>
    <a class="repo-screen-link repo-screen-secondary" :href="docsUrl" :title="docsRepoSlug" target="_blank" rel="noopener">
      <span class="repo-screen-label">
        <svg class="repo-github-icon" viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
          <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
        </svg>
        <span>{{ docsFullLabel }}</span>
      </span>
    </a>
  </div>

  <div v-else class="repo-nav-bar" :class="{ 'is-en': !zh }" @keydown.esc.prevent="close">
    <div class="repo-links-inline">
      <a class="repo-pill repo-pill-primary" :href="FIRMWARE_URL" :title="FIRMWARE_REPO" target="_blank" rel="noopener">
        <svg class="repo-github-icon" viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
          <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
        </svg>
        <span>{{ firmwareNavLabel }}</span>
      </a>
      <a class="repo-pill repo-pill-secondary" :href="docsUrl" :title="docsRepoSlug" target="_blank" rel="noopener">
        <span>{{ docsNavLabel }}</span>
      </a>
    </div>

    <div class="repo-compact">
      <button
        ref="trigger"
        type="button"
        class="repo-compact-trigger"
        :aria-label="zh ? 'GitHub 仓库入口' : 'GitHub repositories'"
        :aria-expanded="open"
        aria-controls="repo-links-panel"
        @click="open = !open"
      >
        <svg class="repo-github-icon" viewBox="0 0 16 16" width="15" height="15" aria-hidden="true">
          <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
        </svg>
        <span class="repo-compact-text">GitHub</span>
        <span class="repo-compact-caret" aria-hidden="true">▾</span>
      </button>
      <button v-if="open" type="button" class="repo-backdrop" :aria-label="zh ? '关闭仓库菜单' : 'Close repository menu'" tabindex="-1" @click="close" />
      <div v-if="open" id="repo-links-panel" class="repo-panel">
        <a class="repo-panel-item repo-panel-primary" :href="FIRMWARE_URL" :title="FIRMWARE_REPO" target="_blank" rel="noopener" @click="open = false">
          <svg class="repo-github-icon" viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
            <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
          </svg>
          <span>{{ firmwareFullLabel }}</span>
        </a>
        <a class="repo-panel-item" :href="docsUrl" :title="docsRepoSlug" target="_blank" rel="noopener" @click="open = false">
          <svg class="repo-github-icon" viewBox="0 0 16 16" width="14" height="14" aria-hidden="true">
            <path fill="currentColor" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0 0 16 8c0-4.42-3.58-8-8-8Z" />
          </svg>
          <span>{{ docsFullLabel }}</span>
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped>
.repo-nav-bar { position: relative; display: flex; align-items: center; flex-shrink: 0; margin-left: 10px; }
.repo-links-inline { display: flex; align-items: center; gap: 6px; }
.repo-github-icon { flex-shrink: 0; }
.repo-pill { display: inline-flex; align-items: center; gap: 5px; border-radius: 999px; font-size: 12px; line-height: 18px; white-space: nowrap; text-decoration: none; transition: border-color .2s, color .2s, background-color .2s; }
.repo-pill-primary { padding: 4px 10px; border: 1px solid var(--vp-c-border); background: var(--vp-c-bg-soft); color: var(--vp-c-text-1); font-weight: 600; }
.repo-pill-primary:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }
.repo-pill-secondary { padding: 4px 10px; border: 1px solid var(--vp-c-divider); background: transparent; color: var(--vp-c-text-2); font-weight: 500; }
.repo-pill-secondary:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }
.repo-pill:focus-visible, .repo-compact-trigger:focus-visible, .repo-panel-item:focus-visible, .repo-screen-link:focus-visible { outline: 2px solid var(--vp-c-brand-1); outline-offset: 2px; }

.repo-compact { display: none; position: relative; }
.repo-compact-trigger { display: inline-flex; align-items: center; gap: 5px; padding: 6px 9px; border: 1px solid var(--vp-c-border); border-radius: 8px; background: var(--vp-c-bg-soft); color: var(--vp-c-text-1); font-size: 12px; font-weight: 600; line-height: 18px; }
.repo-compact-trigger:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }
.repo-compact-caret { font-size: 10px; color: var(--vp-c-text-2); }
.repo-backdrop { position: fixed; inset: 0; z-index: 99; cursor: default; }
.repo-panel { position: absolute; top: 44px; right: 0; z-index: 100; display: flex; flex-direction: column; gap: 8px; min-width: 264px; padding: 12px; border: 1px solid var(--vp-c-divider); border-radius: 12px; background: var(--vp-c-bg); box-shadow: var(--vp-shadow-3); }
.repo-panel-item { display: flex; align-items: center; gap: 8px; padding: 8px 10px; border: 1px solid var(--vp-c-divider); border-radius: 8px; color: var(--vp-c-text-2); font-size: 13px; font-weight: 500; line-height: 1.4; text-decoration: none; white-space: nowrap; }
.repo-panel-primary { background: var(--vp-c-bg-soft); border-color: var(--vp-c-border); color: var(--vp-c-text-1); font-weight: 600; }
.repo-panel-item:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }

@media (min-width: 768px) and (max-width: 1023px) {
  .repo-links-inline { display: none; }
  .repo-compact { display: block; }
}
@media (min-width: 768px) and (max-width: 1179px) {
  .repo-nav-bar.is-en .repo-links-inline { display: none; }
  .repo-nav-bar.is-en .repo-compact { display: block; }
}
@media (min-width: 768px) and (max-width: 899px) {
  .repo-compact-text { display: none; }
}
@media (min-width: 768px) and (max-width: 1079px) {
  .repo-nav-bar.is-en .repo-compact-text { display: none; }
}
@media (max-width: 767px) {
  .repo-nav-bar { display: none; }
}

.repo-screen { display: flex; flex-direction: column; gap: 10px; margin-top: 16px; padding-top: 16px; border-top: 1px solid var(--vp-c-divider); }
.repo-screen-link { display: flex; align-items: center; gap: 10px; padding: 10px 12px; border: 1px solid var(--vp-c-divider); border-radius: 8px; color: var(--vp-c-text-2); font-size: 13px; font-weight: 500; line-height: 1.4; text-decoration: none; }
.repo-screen-primary { border-color: var(--vp-c-border); background: var(--vp-c-bg-soft); color: var(--vp-c-text-1); font-weight: 600; }
.repo-screen-link:hover { border-color: var(--vp-c-brand-1); color: var(--vp-c-brand-1); }
.repo-screen-label { display: inline-flex; align-items: center; gap: 8px; min-width: 0; }
</style>
