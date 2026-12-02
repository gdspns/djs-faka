<script setup lang="ts">
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import DOMPurify from 'dompurify'
import { AlertTriangle, CheckCircle2, Info, Megaphone, X } from 'lucide-vue-next'
import { useLocalized } from '../composables/useProduct'
import { processHtmlForDisplay } from '../utils/content'
import type { HomeAnnouncement } from '../composables/useAnnouncement'

const props = defineProps<{
  announcement: HomeAnnouncement
}>()

const emit = defineEmits<{
  dismiss: []
}>()

const { t } = useI18n()
const { getLocalizedText } = useLocalized()

const title = computed(() => getLocalizedText(props.announcement.title))

const sanitizedContent = computed(() => {
  const raw = getLocalizedText(props.announcement.content)
  const withImages = processHtmlForDisplay(String(raw || ''))
  return DOMPurify.sanitize(withImages, {
    ALLOWED_TAGS: ['p', 'br', 'strong', 'em', 'u', 's', 'code', 'span', 'a'],
    ALLOWED_ATTR: ['href', 'target', 'rel'],
    ALLOW_DATA_ATTR: false,
    ALLOWED_URI_REGEXP: /^(?:https?:|mailto:|tel:|#|\/(?!\/))/i,
  })
})

// 正文为空时退回标题，保证卡片里总有内容
const body = computed(() => {
  const text = sanitizedContent.value.replace(/<[^>]*>/g, '').trim()
  return text ? sanitizedContent.value : title.value
})

const theme = computed(() => {
  switch (props.announcement.type) {
    case 'warning':
      return { icon: AlertTriangle, iconWrap: 'bg-warning-soft text-warning' }
    case 'success':
      return { icon: CheckCircle2, iconWrap: 'bg-success-soft text-success' }
    case 'info':
      return { icon: Info, iconWrap: 'bg-info-soft text-info' }
    default:
      return { icon: Megaphone, iconWrap: 'bg-primary-soft text-primary' }
  }
})

const close = () => emit('dismiss')
</script>

<template>
  <div class="ann-card relative flex items-start gap-3 rounded-2xl border bg-card px-4 py-4 sm:px-5 sm:py-[18px]">
    <span class="ann-card__icon mt-0.5 flex h-8 w-8 shrink-0 items-center justify-center rounded-full" :class="theme.iconWrap">
      <component :is="theme.icon" class="h-4 w-4" aria-hidden="true" />
    </span>

    <div class="min-w-0 flex-1 pr-6">
      <p class="ann-card__title text-[13px] font-semibold text-foreground">{{ t('nav.notice') }}</p>
      <div class="ann-card__body mt-1 text-[13px] leading-6 text-muted-foreground" v-html="body"></div>
    </div>

    <button
      type="button"
      class="ann-card__close absolute right-2.5 top-2.5 rounded-md p-1 text-muted-foreground transition-colors hover:bg-secondary hover:text-foreground focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
      :aria-label="t('announcement.close')"
      :title="t('announcement.close')"
      @click="close"
    >
      <X class="h-3.5 w-3.5" aria-hidden="true" />
    </button>
  </div>
</template>

<style scoped>
/* 后台正文是富文本，卡片里压掉默认段落间距 */
.ann-card__body :deep(p) {
  margin: 0;
}

.ann-card__body :deep(p + p) {
  margin-top: 4px;
}

.ann-card__body :deep(a) {
  color: inherit;
  text-decoration: underline;
  text-underline-offset: 2px;
}

.ann-card__body :deep(img) {
  max-height: 96px;
  border-radius: 8px;
}
</style>
