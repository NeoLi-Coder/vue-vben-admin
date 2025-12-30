<script lang="ts" setup>
import { Page } from '@vben/common-ui';

import { NCard } from 'naive-ui';

const rows = [1, 2, 3, 4];
</script>

<template>
  <Page>
    <NCard title="行式布局示例" class="mb-4">
      <div class="space-y-4">
        <div
          v-for="row in rows"
          :key="row"
          class="rounded border border-gray-300 bg-gray-50 p-4"
        >
          <div class="mb-2 text-lg font-semibold">行 {{ row }}</div>
          <div class="text-gray-600">
            这是第 {{ row }} 行的内容区域，展示了垂直排列的布局效果。
          </div>
        </div>
      </div>

      <div class="mt-6 rounded border border-green-200 bg-green-50 p-3">
        <div class="text-sm text-green-700">
          这是一个行式布局示例，展示了垂直排列的布局方式。
        </div>
      </div>
    </NCard>
  </Page>
</template>
