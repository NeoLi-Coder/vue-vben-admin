<script lang="ts" setup>
import { Page } from '@vben/common-ui';

import { NCard } from 'naive-ui';

const gridItems = [1, 2, 3, 4, 5, 6, 7, 8, 9];
</script>

<template>
  <Page>
    <NCard title="网格布局示例" class="mb-4">
      <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 md:grid-cols-3">
        <div
          v-for="item in gridItems"
          :key="item"
          class="rounded border border-gray-300 bg-gray-50 p-4"
        >
          <div class="mb-2 text-lg font-semibold">项目 {{ item }}</div>
          <div class="text-gray-600">
            这是网格布局中的第 {{ item }} 个项目，展示了响应式网格布局的效果。
          </div>
        </div>
      </div>

      <div class="mt-6 rounded border border-purple-200 bg-purple-50 p-3">
        <div class="text-sm text-purple-700">
          这是一个网格布局示例，展示了在不同屏幕尺寸下的自适应网格效果。
        </div>
      </div>
    </NCard>
  </Page>
</template>
