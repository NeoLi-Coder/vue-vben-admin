<script setup lang="ts">
import { ref } from 'vue';

import { Page } from '@vben/common-ui';

import {
  NBadge,
  NButton,
  NCard,
  NInputNumber,
  NSelect,
  NSpace,
} from 'naive-ui';

// 徽章配置
const badgeConfig = ref({
  count: 5,
  max: 99,
  type: 'default' as 'default' | 'error' | 'info' | 'success' | 'warning',
  showZero: false,
  dot: false,
  processing: false,
});

const badgeTypes = [
  { label: '默认', value: 'default' as const },
  { label: '信息', value: 'info' as const },
  { label: '成功', value: 'success' as const },
  { label: '警告', value: 'warning' as const },
  { label: '错误', value: 'error' as const },
];

// 徽章示例数据
const badgeExamples = [
  { label: '消息通知', count: 3, type: 'info' as const },
  { label: '待办事项', count: 12, type: 'warning' as const },
  { label: '系统警报', count: 0, type: 'error' as const, showZero: true },
  { label: '新功能', dot: true, type: 'success' as const },
  { label: '处理中', count: 1, type: 'info' as const, processing: true },
];
</script>

<template>
  <Page title="徽章示例">
    <NCard title="徽章配置" class="mb-4">
      <div class="space-y-4">
        <NSpace vertical>
          <div class="flex items-center">
            <span class="w-24">徽章数量:</span>
            <NInputNumber
              v-model:value="badgeConfig.count"
              :min="0"
              :max="999"
              style="width: 100px"
            />
          </div>

          <div class="flex items-center">
            <span class="w-24">最大显示:</span>
            <NInputNumber
              v-model:value="badgeConfig.max"
              :min="1"
              :max="999"
              style="width: 100px"
            />
          </div>

          <div class="flex items-center">
            <span class="w-24">徽章类型:</span>
            <NSelect
              v-model:value="badgeConfig.type"
              :options="badgeTypes"
              style="width: 120px"
            />
          </div>

          <div class="flex items-center">
            <span class="w-24">显示零值:</span>
            <NButton
              :type="badgeConfig.showZero ? 'primary' : 'default'"
              @click="badgeConfig.showZero = !badgeConfig.showZero"
            >
              {{ badgeConfig.showZero ? '显示' : '隐藏' }}
            </NButton>
          </div>

          <div class="flex items-center">
            <span class="w-24">圆点模式:</span>
            <NButton
              :type="badgeConfig.dot ? 'primary' : 'default'"
              @click="badgeConfig.dot = !badgeConfig.dot"
            >
              {{ badgeConfig.dot ? '圆点' : '数字' }}
            </NButton>
          </div>

          <div class="flex items-center">
            <span class="w-24">处理状态:</span>
            <NButton
              :type="badgeConfig.processing ? 'primary' : 'default'"
              @click="badgeConfig.processing = !badgeConfig.processing"
            >
              {{ badgeConfig.processing ? '处理中' : '正常' }}
            </NButton>
          </div>
        </NSpace>
      </div>
    </NCard>

    <NCard title="徽章预览" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">自定义徽章:</h4>
          <NSpace>
            <NBadge
              :value="badgeConfig.count"
              :max="badgeConfig.max"
              :type="badgeConfig.type"
              :show-zero="badgeConfig.showZero"
              :dot="badgeConfig.dot"
              :processing="badgeConfig.processing"
            >
              <NButton>通知</NButton>
            </NBadge>

            <NBadge
              :value="badgeConfig.count"
              :max="badgeConfig.max"
              :type="badgeConfig.type"
              :show-zero="badgeConfig.showZero"
              :dot="badgeConfig.dot"
              :processing="badgeConfig.processing"
            >
              <div
                class="flex h-10 w-10 items-center justify-center rounded bg-gray-200"
              >
                <span class="text-gray-600">图标</span>
              </div>
            </NBadge>
          </NSpace>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">徽章示例:</h4>
          <NSpace>
            <div
              v-for="(example, index) in badgeExamples"
              :key="index"
              class="flex items-center space-x-2"
            >
              <NBadge
                :value="example.count"
                :type="example.type"
                :show-zero="example.showZero"
                :dot="example.dot"
                :processing="example.processing"
              >
                <NButton>{{ example.label }}</NButton>
              </NBadge>
            </div>
          </NSpace>
        </div>
      </div>
    </NCard>

    <NCard title="徽章使用场景" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">常见应用:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>消息通知数量提示</li>
            <li>待办事项计数</li>
            <li>新功能提示（圆点模式）</li>
            <li>系统状态指示</li>
            <li>数据统计展示</li>
          </ul>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">最佳实践:</h4>
          <ul class="list-inside list-disc space-y-1 text-gray-600">
            <li>使用合适的颜色类型表示不同状态</li>
            <li>设置合理的最大值避免显示过长数字</li>
            <li>圆点模式适合表示有新内容但无需具体数量</li>
            <li>处理中状态适合表示异步操作进度</li>
          </ul>
        </div>
      </div>
    </NCard>
  </Page>
</template>
