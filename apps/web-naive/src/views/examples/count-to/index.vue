<script lang="ts" setup>
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NButton, NCard, NInputNumber } from 'naive-ui';

const startVal = ref(0);
const endVal = ref(1000);
const duration = ref(2000);
const countValue = ref(0);

function startCount() {
  countValue.value = startVal.value;
  const increment = (endVal.value - startVal.value) / (duration.value / 16);
  let current = startVal.value;

  const timer = setInterval(() => {
    current += increment;
    if (current >= endVal.value) {
      countValue.value = endVal.value;
      clearInterval(timer);
    } else {
      countValue.value = Math.floor(current);
    }
  }, 16);
}

function resetCount() {
  countValue.value = startVal.value;
}
</script>

<template>
  <Page>
    <NCard title="数字动画示例" class="mb-4">
      <div class="space-y-6">
        <div class="flex items-center space-x-4">
          <div class="w-32">起始值:</div>
          <NInputNumber v-model:value="startVal" :min="0" :max="10000" />
        </div>

        <div class="flex items-center space-x-4">
          <div class="w-32">结束值:</div>
          <NInputNumber v-model:value="endVal" :min="0" :max="10000" />
        </div>

        <div class="flex items-center space-x-4">
          <div class="w-32">持续时间(ms):</div>
          <NInputNumber v-model:value="duration" :min="100" :max="10000" />
        </div>

        <div class="flex space-x-2">
          <NButton type="primary" @click="startCount">开始计数</NButton>
          <NButton @click="resetCount">重置</NButton>
        </div>

        <div class="text-center">
          <div class="text-4xl font-bold text-blue-600">{{ countValue }}</div>
          <div class="mt-2 text-sm text-gray-500">当前计数值</div>
        </div>
      </div>
    </NCard>
  </Page>
</template>
