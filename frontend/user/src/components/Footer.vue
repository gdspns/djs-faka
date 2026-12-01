<template>
  <footer
    v-if="hasBrand"
    class="relative bg-card/90 text-muted-foreground border-t overflow-hidden">
    <div class="container mx-auto px-4 py-12 relative">
      <div class="flex items-center space-x-3">
        <img
          v-if="brandLogo"
          :src="brandLogo"
          :alt="brandSiteName"
          class="h-9 max-w-[180px] object-contain"
        />
        <div
          v-else-if="brandSiteName"
          class="w-8 h-8 bg-foreground rounded-lg flex items-center justify-center">
          <span class="text-background font-bold text-sm">{{ brandInitial }}</span>
        </div>
        <h3 v-if="brandSiteName" class="text-foreground text-xl font-bold tracking-tight">{{ brandSiteName }}</h3>
      </div>
      <p v-if="brandDescription" class="mt-6 text-sm leading-relaxed max-w-sm text-muted-foreground">
        {{ brandDescription }}
      </p>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useFooterConfig } from '../composables/useFooterConfig'

const { brandSiteName, brandInitial, brandLogo, brandDescription } = useFooterConfig()

const hasBrand = computed(() => Boolean(brandSiteName.value || brandLogo.value || brandDescription.value))
</script>
