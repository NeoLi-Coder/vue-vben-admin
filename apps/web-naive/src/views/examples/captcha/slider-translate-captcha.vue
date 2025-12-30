<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NMessageProvider, useMessage } from 'naive-ui';

const message = useMessage();

const translateValue = ref(0);
const targetPosition = ref(Math.floor(Math.random() * 200) + 50);
const isVerified = ref(false);

function handleTranslate(value: number) {
  const diff = Math.abs(value - targetPosition.value);
  if (diff <= 5) {
    isVerified.value = true;
    message.success('平移验证成功！');
  }
}

function resetVerify() {
  translateValue.value = 0;
  targetPosition.value = Math.floor(Math.random() * 200) + 50;
  isVerified.value = false;
}
</script>

<script lang="ts">
function startDrag(event: MouseEvent) {
  // 简化实现，实际项目中需要完整的拖拽逻辑
  console.warn('开始拖拽', event);
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="平移验证码示例" class="mb-4">
        <div class="space-y-4">
          <div>
            <div class="mb-2 text-sm font-medium">请将滑块移动到正确位置</div>
            <div class="relative h-12 w-64 rounded border bg-gray-100">
              <div
                class="absolute left-0 top-0 h-12 w-12 cursor-pointer rounded bg-blue-500"
                :style="{ left: `${translateValue}px` }"
                @mousedown="startDrag"
              ></div>
              <div
                class="absolute top-0 h-full w-2 bg-green-500"
                :style="{ left: `${targetPosition}px` }"
              ></div>
            </div>
            <input
              type="range"
              v-model="translateValue"
              min="0"
              max="250"
              class="mt-2 w-full"
              @change="handleTranslate(translateValue)"
            />
            <div class="mt-2 text-sm text-gray-600">
              当前位置：{{ translateValue }}px
            </div>
          </div>

          <div
            v-if="isVerified"
            class="rounded border border-green-200 bg-green-50 p-3"
          >
            <div class="font-medium text-green-700">验证状态：已通过</div>
            <div class="text-sm text-green-600">平移验证成功</div>
          </div>

          <div>
            <NButton @click="resetVerify" :disabled="!isVerified">
              重新验证
            </NButton>
          </div>
        </div>
      </NCard>
    </NMessageProvider>
  </Page>
</template>
