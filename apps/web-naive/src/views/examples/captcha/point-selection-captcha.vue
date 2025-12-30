<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NMessageProvider, useMessage } from 'naive-ui';

const message = useMessage();

const selectedPoints = ref<{ x: number; y: number }[]>([]);
const targetPoints = ref([
  { x: 50, y: 50 },
  { x: 150, y: 100 },
  { x: 200, y: 200 },
]);
const isVerified = ref(false);

function handleCanvasClick(event: MouseEvent) {
  const rect = (event.target as HTMLElement).getBoundingClientRect();
  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;

  selectedPoints.value.push({ x, y });

  // 简化验证逻辑
  if (selectedPoints.value.length >= 3) {
    isVerified.value = true;
    message.success('点选验证成功！');
  }
}

function resetVerify() {
  selectedPoints.value = [];
  isVerified.value = false;
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="点选验证码示例" class="mb-4">
        <div class="space-y-4">
          <div>
            <div class="mb-2 text-sm font-medium">请在图片上点击指定位置</div>
            <div
              class="relative h-64 w-full cursor-crosshair rounded border border-gray-300 bg-gray-100"
              @click="handleCanvasClick"
            >
              <!-- 目标点标记 -->
              <div
                v-for="(point, index) in targetPoints"
                :key="index"
                class="absolute h-4 w-4 -translate-x-2 -translate-y-2 rounded-full bg-red-500"
                :style="{ left: `${point.x}px`, top: `${point.y}px` }"
              ></div>

              <!-- 用户选择的点 -->
              <div
                v-for="(point, index) in selectedPoints"
                :key="`selected-${index}`"
                class="absolute h-4 w-4 -translate-x-2 -translate-y-2 rounded-full bg-blue-500"
                :style="{ left: `${point.x}px`, top: `${point.y}px` }"
              ></div>
            </div>
          </div>

          <div
            v-if="isVerified"
            class="rounded border border-green-200 bg-green-50 p-3"
          >
            <div class="font-medium text-green-700">验证状态：已通过</div>
            <div class="text-sm text-green-600">点选验证成功</div>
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
