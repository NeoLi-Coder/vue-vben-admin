<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NCard, NMessageProvider, useMessage } from 'naive-ui';

const message = useMessage();

const sliderValue = ref(0);
const isVerified = ref(false);

function handleVerify(value: number) {
  if (value >= 95) {
    isVerified.value = true;
    message.success('验证成功！');
  } else {
    message.warning('请将滑块拖动到最右侧完成验证');
  }
}

function resetVerify() {
  sliderValue.value = 0;
  isVerified.value = false;
}
</script>

<template>
  <Page>
    <NMessageProvider>
      <NCard title="滑块验证码示例" class="mb-4">
        <div class="space-y-4">
          <div>
            <div class="mb-2 text-sm font-medium">基础滑块验证</div>
            <div class="flex items-center space-x-4">
              <div class="relative h-2 w-64 rounded-full bg-gray-100">
                <div
                  class="h-2 rounded-full bg-blue-500 transition-all duration-300"
                  :style="{ width: `${sliderValue}%` }"
                ></div>
                <input
                  type="range"
                  v-model="sliderValue"
                  min="0"
                  max="100"
                  class="absolute inset-0 h-full w-full cursor-pointer opacity-0"
                  @change="handleVerify(sliderValue)"
                />
              </div>
              <span class="text-sm text-gray-600">{{ sliderValue }}%</span>
            </div>
          </div>

          <div
            v-if="isVerified"
            class="rounded border border-green-200 bg-green-50 p-3"
          >
            <div class="font-medium text-green-700">验证状态：已通过</div>
            <div class="text-sm text-green-600">滑块验证成功</div>
          </div>

          <div>
            <NButton @click="resetVerify" :disabled="!isVerified">
              重置验证
            </NButton>
          </div>
        </div>
      </NCard>
    </NMessageProvider>
  </Page>
</template>
