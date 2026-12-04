<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useData } from 'vitepress'
import { MButton, MDialog } from 'material/vue'

const { lang } = useData()
const open = ref(false)
const showKeyboardFocus = ref(false)
const copy = {
  'zh-CN': {
    title: '你正在浏览旧版网站',
    warning: '旧网站内的文档不再更新。',
    details: '请前往新版网站查看最新的项目文档、更新日志和构建指南。',
    stay: '继续浏览旧版',
    upgrade: '打开新版网站',
    url: 'https://uwuaosp.uwuniverse.org/',
  },
  'zh-TW': {
    title: '你正在瀏覽舊版網站',
    warning: '舊網站內的文件不再更新。',
    details: '請前往新版網站查看最新的專案文件、更新日誌和建置指南。',
    stay: '繼續瀏覽舊版',
    upgrade: '開啟新版網站',
    url: 'https://uwuaosp.uwuniverse.org/',
  },
  'en-US': {
    title: 'You’re browsing the legacy site',
    warning: 'Documentation on this site is no longer updated.',
    details: 'Visit the new site for the latest project documentation, changelog, and build guides.',
    stay: 'Stay on the legacy site',
    upgrade: 'Open the new site',
    url: 'https://uwuaosp.uwuniverse.org/en/',
  },
}
const t = computed(() => copy[lang.value as keyof typeof copy] ?? copy['zh-CN'])

onMounted(() => {
  open.value = true
})

function dismiss() {
  open.value = false
}

function visitNewSite() {
  dismiss()
  window.location.assign(t.value.url)
}
</script>

<template>
  <MDialog
    class="legacy-notice"
    :class="{ 'notice-keyboard-focus': showKeyboardFocus }"
    size="small"
    animation="fade"
    :open="open"
    :aria-label="t.title"
    no-close-on-scrim-click
    @keydown.tab="showKeyboardFocus = true"
    @close="dismiss"
  >
    <template #headline>
      <span class="notice-heading">
        <svg class="notice-icon" viewBox="0 0 24 24" aria-hidden="true">
          <path fill="currentColor" d="M1 21h22L12 2 1 21zm12-3h-2v-2h2v2zm0-4h-2v-4h2v4z" />
        </svg>
        <span>{{ t.title }}</span>
      </span>
    </template>
    <div class="notice-copy">
      <p><strong>{{ t.warning }}</strong></p>
      <p>{{ t.details }}</p>
    </div>
    <template #actions>
      <div class="notice-actions">
        <MButton variant="outlined" @click="dismiss">{{ t.stay }}</MButton>
        <MButton variant="filled" @click="visitNewSite">{{ t.upgrade }}</MButton>
      </div>
    </template>
  </MDialog>
</template>

<style scoped>
/* Match the current website's Monet roles (blue seed #97CEFB, warning seed #aa6b00). */
.legacy-notice {
  --mtrl-sys-color-primary: #29638a;
  --mtrl-sys-color-on-primary: #fff;
  --mtrl-sys-color-secondary: #50606f;
  --mtrl-sys-color-surface-container-high: #e5e8ed;
  --mtrl-sys-color-on-surface: #181c20;
  --mtrl-sys-color-on-surface-variant: #41474d;
  --mtrl-sys-color-outline-variant: #c1c7ce;
  --mtrl-sys-color-scrim: #000;
  --notice-warning: #a46e17;
  --mtrl-ref-typeface-brand: 'Google Sans', system-ui, sans-serif;
  --mtrl-ref-typeface-plain: var(--mtrl-ref-typeface-brand);
  --mtrl-button-shape: 999px;
  --mtrl-button-shape-pressed: 999px;
}
:global(.dark .legacy-notice) {
  --mtrl-sys-color-primary: #97ccf8;
  --mtrl-sys-color-on-primary: #00344f;
  --mtrl-sys-color-secondary: #b8c8d9;
  --mtrl-sys-color-surface-container-high: #262a2e;
  --mtrl-sys-color-on-surface: #e0e3e8;
  --mtrl-sys-color-on-surface-variant: #c1c7ce;
  --mtrl-sys-color-outline-variant: #41474d;
  --notice-warning: #ffca7b;
}
.legacy-notice::part(dialog) {
  width: min(400px, calc(100% - 32px));
  min-width: 0;
  max-width: none;
  margin: auto;
  overflow: auto;
}
.legacy-notice::part(dialog),
.legacy-notice::part(dialog)::backdrop,
.legacy-notice::part(header),
.legacy-notice::part(content),
.legacy-notice::part(footer) {
  transition: none;
}
.notice-heading {
  display: grid;
  justify-items: center;
  gap: 12px;
  text-align: center;
  text-wrap: balance;
  font-weight: 600;
}
.notice-icon {
  width: 40px;
  height: 40px;
  color: var(--notice-warning);
}
.notice-copy {
  display: grid;
  gap: 8px;
  text-align: center;
  text-wrap: pretty;
}
.notice-copy strong { color: var(--mtrl-sys-color-on-surface); }
.notice-actions {
  display: grid;
  width: 100%;
  gap: 8px;
}
.notice-actions m-button {
  display: grid;
  -webkit-tap-highlight-color: transparent;
}
.notice-actions m-button::part(button) {
  width: 100%;
  height: 52px;
  -webkit-tap-highlight-color: transparent;
}
.legacy-notice:not(.notice-keyboard-focus) m-button::part(button):focus-visible {
  outline: none;
}
.legacy-notice:not(.notice-keyboard-focus) m-button::part(button):focus-visible::before {
  opacity: 0;
}
.notice-keyboard-focus m-button::part(button):focus-visible {
  outline: 2px solid var(--mtrl-sys-color-secondary);
  outline-offset: -4px;
}
</style>
