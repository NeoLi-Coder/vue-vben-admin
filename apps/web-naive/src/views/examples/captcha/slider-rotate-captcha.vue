<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NMessageProvider, useMessage } from 'naive-ui';

const message = useMessage();

const rotateValue = ref(0);
const targetAngle = ref(Math.floor(Math.random() * 360));
const isVerified = ref(false);

function handleRotate(value: number) {
  const diff = Math.abs(value - targetAngle.value);
  if (diff <= 10) {
    isVerified.value = true;
    message.success('旋转验证成功！');
  }
}

function resetVerify() {
  rotateValue.value = 0;
  targetAngle.value = Math.floor(Math.random() * 360);
  isVerified.value = false;
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="旋转验证码示例" class="mb-4">
        <div class="space-y-4">
          <div>
            <div class="mb-2 text-sm font-medium">
              请将图片旋转到正确角度：{{ targetAngle }}°
            </div>
            <div class="flex items-center space-x-4">
              <div
                class="relative h-32 w-32 rounded border-2 border-dashed border-gray-300"
              >
                <div
                  class="flex h-full w-full items-center justify-center bg-blue-100"
                  :style="{ transform: `rotate(${rotateValue}deg)` }"
                >
                  <div class="h-4 w-4 rounded-full bg-blue-500"></div>
                </div>
              </div>
              <div class="flex-1">
                <input
                  type="range"
                  v-model="rotateValue"
                  min="0"
                  max="360"
                  class="w-full"
                  @change="handleRotate(rotateValue)"
                />
                <div class="mt-2 text-sm text-gray-600">
                  当前角度：{{ rotateValue }}°
                </div>
              </div>
            </div>
          </div>

          <div
            v-if="isVerified"
            class="rounded border border-green-200 bg-green-50 p-3"
          >
            <div class="font-medium text-green-700">验证状态：已通过</div>
            <div class="text-sm text-green-600">旋转验证成功</div>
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
