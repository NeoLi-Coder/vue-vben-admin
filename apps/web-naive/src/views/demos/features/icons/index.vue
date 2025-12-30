<script setup lang="ts">
import { computed, ref } from 'vue';

import { Page } from '@vben/common-ui';

import { NCard, NGrid, NGridItem, NInput } from 'naive-ui';

// 模拟图标数据
const icons = [
  { name: 'home', label: '首页', color: 'text-blue-500' },
  { name: 'user', label: '用户', color: 'text-green-500' },
  { name: 'settings', label: '设置', color: 'text-purple-500' },
  { name: 'search', label: '搜索', color: 'text-orange-500' },
  { name: 'download', label: '下载', color: 'text-red-500' },
  { name: 'upload', label: '上传', color: 'text-indigo-500' },
  { name: 'heart', label: '收藏', color: 'text-pink-500' },
  { name: 'star', label: '评分', color: 'text-yellow-500' },
  { name: 'bell', label: '通知', color: 'text-teal-500' },
  { name: 'mail', label: '邮件', color: 'text-cyan-500' },
  { name: 'calendar', label: '日历', color: 'text-gray-500' },
  { name: 'lock', label: '安全', color: 'text-red-600' },
];

const searchText = ref('');

const filteredIcons = computed(() => {
  if (!searchText.value) return icons;
  return icons.filter(
    (icon) =>
      icon.name.includes(searchText.value.toLowerCase()) ||
      icon.label.includes(searchText.value),
  );
});

function copyIconName(iconName: string) {
  navigator.clipboard.writeText(iconName);
}
</script>

<template>
  <Page title="图标示例">
    <NCard title="图标库展示" class="mb-4">
      <div class="space-y-4">
        <div>
          <NInput
            v-model:value="searchText"
            placeholder="搜索图标名称或标签..."
            clearable
          />
        </div>

        <NGrid :cols="4" :x-gap="16" :y-gap="16">
          <NGridItem v-for="icon in filteredIcons" :key="icon.name">
            <div
              class="flex cursor-pointer flex-col items-center rounded-lg border border-gray-200 p-4 transition-shadow hover:shadow-md"
              @click="copyIconName(icon.name)"
            >
              <div class="mb-2 text-2xl" :class="[icon.color]">
                <!-- 这里使用模拟的图标，实际项目中可以替换为真实的图标组件 -->
                <span class="inline-block h-6 w-6 rounded bg-current"></span>
              </div>
              <div class="text-sm font-medium text-gray-700">
                {{ icon.label }}
              </div>
              <div class="mt-1 text-xs text-gray-500">{{ icon.name }}</div>
            </div>
          </NGridItem>
        </NGrid>

        <div
          v-if="filteredIcons.length === 0"
          class="py-8 text-center text-gray-500"
        >
          未找到匹配的图标
        </div>
      </div>
    </NCard>

    <NCard title="图标使用说明" class="mb-4">
      <div class="space-y-4">
        <div>
          <h4 class="mb-2 font-semibold">基本用法:</h4>
          <div class="rounded bg-gray-50 p-3">
            <code class="text-sm"
              >&lt;n-icon&gt;&lt;HomeOutlined /&gt;&lt;/n-icon&gt;</code
            >
          </div>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">带颜色的图标:</h4>
          <div class="rounded bg-gray-50 p-3">
            <code class="text-sm"
              >&lt;n-icon color="#ff0000"&gt;&lt;HeartOutlined
              /&gt;&lt;/n-icon&gt;</code
            >
          </div>
        </div>

        <div>
          <h4 class="mb-2 font-semibold">不同尺寸:</h4>
          <div class="rounded bg-gray-50 p-3">
            <code class="text-sm"
              >&lt;n-icon size="24"&gt;&lt;StarOutlined
              /&gt;&lt;/n-icon&gt;</code
            >
          </div>
        </div>
      </div>
    </NCard>

    <div class="mt-4 rounded bg-gray-50 p-4">
      <h4 class="mb-2 font-semibold">操作说明:</h4>
      <ul class="list-inside list-disc space-y-1 text-gray-600">
        <li>点击图标可以复制图标名称</li>
        <li>使用搜索框可以快速查找图标</li>
        <li>图标支持多种颜色和尺寸配置</li>
      </ul>
    </div>
  </Page>
</template>
