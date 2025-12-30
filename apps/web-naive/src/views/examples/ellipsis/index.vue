<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInput } from 'naive-ui';

const text = ref(
  '这是一段很长的文本，当文本内容超过容器宽度时，会自动显示省略号。你可以调整文本内容来测试不同的显示效果。',
);
const maxWidth = ref(200);

function resetText() {
  text.value =
    '这是一段很长的文本，当文本内容超过容器宽度时，会自动显示省略号。你可以调整文本内容来测试不同的显示效果。';
  maxWidth.value = 200;
}
</script>

<template>
  <Page>
    <NCard title="文本省略示例" class="mb-4">
      <div class="space-y-4">
        <div>
          <div class="mb-2 text-sm font-medium">文本内容</div>
          <NInput
            v-model:value="text"
            type="textarea"
            :rows="3"
            placeholder="请输入文本内容"
          />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">容器最大宽度 (px)</div>
          <NInput v-model:value="maxWidth" type="number" :min="50" :max="800" />
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">显示效果</div>
          <div
            class="rounded border border-gray-300 bg-gray-50 p-3"
            :style="{ maxWidth: `${maxWidth}px` }"
          >
            <div class="truncate">{{ text }}</div>
          </div>
        </div>

        <div>
          <div class="mb-2 text-sm font-medium">多行省略 (CSS 实现)</div>
          <div
            class="rounded border border-gray-300 bg-gray-50 p-3"
            :style="{
              maxWidth: `${maxWidth}px`,
              display: '-webkit-box',
              WebkitLineClamp: 3,
              WebkitBoxOrient: 'vertical',
              overflow: 'hidden',
            }"
          >
            {{ text }}
          </div>
        </div>

        <div>
          <NButton @click="resetText"> 重置 </NButton>
        </div>

        <div class="rounded bg-gray-50 p-3">
          <div class="text-sm text-gray-600">
            这是一个文本省略示例，展示了单行和多行文本省略的效果。
          </div>
        </div>
      </div>
    </NCard>
  </Page>
</template>
