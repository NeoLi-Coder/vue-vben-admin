<script lang="ts" setup>
import { Page } from '@vben/common-ui';

import { NCard } from 'naive-ui';

const columns = [1, 2, 3, 4];
</script>

<template>
  <Page>
    <NCard title="列式布局示例" class="mb-4">
      <div class="grid grid-cols-1 gap-4 md:grid-cols-2 lg:grid-cols-4">
        <div
          v-for="col in columns"
          :key="col"
          class="rounded border border-gray-300 bg-gray-50 p-4"
        >
          <div class="mb-2 text-lg font-semibold">列 {{ col }}</div>
          <div class="text-gray-600">
            这是第 {{ col }} 列的内容区域，展示了响应式网格布局的效果。
          </div>
        </div>
      </div>

      <div class="mt-6 rounded border border-blue-200 bg-blue-50 p-3">
        <div class="text-sm text-blue-700">
          这是一个响应式列式布局示例，展示了在不同屏幕尺寸下的自适应效果。
        </div>
      </div>
    </NCard>
  </Page>
</template>
